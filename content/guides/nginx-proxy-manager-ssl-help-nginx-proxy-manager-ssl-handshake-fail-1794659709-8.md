---
title: "Nginx Proxy Manager SSL Handshake Failed: Chain, SNI, TLS Checks"
description: "Diagnose an Nginx Proxy Manager SSL handshake failure when the certificate exists: check chain order, SNI, TLS versions, and proxy host bindings."
seo_title: "Nginx Proxy Manager SSL Handshake Failed: Chain, SNI, and TLS Checks"
seo_description: "Diagnose an Nginx Proxy Manager SSL handshake failure when the certificate exists: check chain order, SNI, TLS versions, and proxy host bindings."
keywords:
  - "nginx proxy manager ssl handshake failed"
date: "2026-11-17T08:03:33+08:00"
publishDate: "2026-11-17T08:03:33+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

When a browser reports an SSL handshake failure on a site published through Nginx Proxy Manager, the certificate usually does exist and the proxy host is enabled. The most common root cause is that the client never receives the certificate you think it does: the handshake is answered by a different server block, a missing intermediate chain, or a TLS version the client and server cannot agree on. This guide walks through **nginx proxy manager ssl handshake failed** symptoms in the order that isolates the fault fastest, from the client side inward to the Nginx config.

## Quick triage: match the signal to the layer

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| `ERR_SSL_PROTOCOL_ERROR` or `SSL_ERROR_NO_CYPHER_OVERLAP` | TLS version or cipher mismatch, or plain HTTP served on 443 | `curl -vk https://host` and read the negotiated protocol |
| `ERR_CERT_COMMON_NAME_INVALID` with a valid cert in the UI | Wrong proxy host matched, or SNI not sent | `openssl s_client -connect host:443 -servername host` |
| `ERR_CERT_AUTHORITY_INVALID` only on some devices | Missing intermediate chain in the fullchain file | `openssl s_client -showcerts` and count the chain |
| Handshake fails on port 443 but works on 80 | Another service (host Nginx, Apache, Docker port conflict) owns 443 | `ss -ltnp | grep :443` on the host |
| Handshake fails only from outside the LAN | Router port forward or firewall terminating TLS | Test from an external network and compare |
| `no peer certificate available` | Nginx returned a plain HTTP response to a TLS ClientHello | Check the proxy host's SSL tab and the generated config |

## Reproduce the failure from the command line

Start outside the browser. Browsers hide the handshake detail behind a generic error page, while OpenSSL shows exactly where the negotiation stops.

```bash
# 1. What does the server actually present?
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>&1 | \
  grep -E "subject=|issuer=|Verify return code|Protocol|Cipher"

# 2. Force TLS 1.2 and TLS 1.3 separately to isolate a version mismatch
openssl s_client -connect example.com:443 -servername example.com -tls1_2 </dev/null
openssl s_client -connect example.com:443 -servername example.com -tls1_3 </dev/null

# 3. Full certificate chain, in the order the server sends it
openssl s_client -connect example.com:443 -servername example.com -showcerts </dev/null

# 4. Verbose curl, which mirrors what most clients do
curl -vk https://example.com/ -o /dev/null
```

Read the output in this order: if `Verify return code` is `0 (ok)` but the browser still fails, the problem is client-side or SNI-related. If it is `21 (unable to verify the first certificate)`, the intermediate is missing. If the connection closes before any certificate appears, Nginx is not the listener on that port.

On the Nginx Proxy Manager host, confirm which process owns the port and inspect the generated config:

```bash
sudo ss -ltnp | grep -E ':443|:80'
docker ps --format '{{.Names}}\t{{.Ports}}' | grep -i proxy

# Generated per-host configs live inside the container
docker exec -it nginx-proxy-manager ls /etc/nginx/conf.d/
docker exec -it nginx-proxy-manager cat /etc/nginx/conf.d/proxy_host_12.conf

# Error log for handshake-level messages
docker exec -it nginx-proxy-manager tail -n 100 /data/logs/proxy-host-12_error.log
```

Typical log lines that confirm the diagnosis: `no "ssl_certificate" is defined for the "listen ... ssl" directive` means the SSL tab was never saved with a certificate; `SSL_do_handshake() failed (SSL: error:...:no shared cipher)` means a cipher or protocol mismatch; `cannot load certificate` means the cert path inside the container is wrong or the file was removed.

## Check the certificate file itself

Nginx Proxy Manager stores certificates under `/data/letsencrypt/live/npm-<id>/` inside the container. Verify the fullchain contains the leaf plus intermediates, in that order:

```bash
docker exec -it nginx-proxy-manager sh -c \
  'openssl crl2pkcs7 -nocrl -certfile /data/letsencrypt/live/npm-12/fullchain.pem | \
   openssl pkcs7 -print_certs -noout'
```

You should see the leaf certificate first, then one or more intermediates. A single entry means the chain is incomplete and clients without a cached intermediate will reject the handshake. If the certificate was issued by a DNS challenge provider, confirm the record actually propagated; the steps in [Nginx Proxy Manager DNS Challenge Failed: Fix the TXT Record Rejection](/guides/nginx-proxy-manager-ssl-help-nginx-proxy-manager-dns-challenge-fail-1794652160-6/) cover that path. If the certificate is expired or the renewal job has been failing, start with [Nginx Proxy Manager Certbot Renewal Failed: A Step-by-Step Diagnosis](/guides/nginx-proxy-manager-ssl-help-nginx-proxy-manager-certbot-renewal-fa-1794659702-6/).

## Safe repair sequence

Make a backup before touching anything. The database and certificate directory are the two things you cannot regenerate quickly.

```bash
# Backup the NPM data volume (adjust the path to your compose volume)
sudo tar czf ~/npm-backup-$(date +%F).tar.gz /path/to/npm/data

# Snapshot the current generated config for the affected host
docker exec -it nginx-proxy-manager cat /etc/nginx/conf.d/proxy_host_12.conf > ~/proxy_host_12.conf.bak
```

Then apply fixes in this order, testing after each:

1. **Confirm the proxy host binding.** In the NPM UI, open Hosts → Proxy Hosts, edit the host, and check that the Domain Names field matches the exact hostname clients request. A mismatch means SNI selects a different server block and the handshake uses the wrong certificate.
2. **Re-select the certificate.** On the SSL tab, choose the certificate from the dropdown, enable Force SSL only after the handshake works, and save. This rewrites the `ssl_certificate` and `ssl_certificate_key` lines in the generated config.
3. **Fix the chain.** If `fullchain.pem` is missing intermediates, re-issue the certificate rather than editing the file by hand. Manual edits are overwritten on the next renewal.
4. **Resolve port conflicts.** If `ss -ltnp` shows a host-level Nginx or Apache on 443, stop it or move NPM to different host ports and update the router forward.
5. **Align TLS settings.** If clients are old and the server only offers TLS 1.3, or the reverse, adjust the SSL protocols in the Advanced tab of the proxy host. Keep TLS 1.2 and 1.3 enabled unless you have a specific reason not to.

After each change, reload rather than restart to keep downtime short:

```bash
docker exec -it nginx-proxy-manager nginx -t && \
docker exec -it nginx-proxy-manager nginx -s reload
```

### Verification pass condition

The repair is complete when all of the following hold from an external network:

- `openssl s_client -connect example.com:443 -servername example.com` returns `Verify return code: 0 (ok)`.
- The chain output lists the leaf plus at least one intermediate.
- `curl -sI https://example.com/` returns an HTTP status line, not a TLS error.
- A browser in a private window loads the site without a certificate warning.

If any check still fails, revert with the backup:

```bash
sudo tar xzf ~/npm-backup-YYYY-MM-DD.tar.gz -C /
docker restart nginx-proxy-manager
```

## When the handshake succeeds but the browser still complains

A successful `openssl` test with a browser warning usually points to a client-side trust store, a mixed-content resource, or an HSTS policy that pins the wrong host. If the site redirects in a loop after enabling Force SSL, see [Nginx Proxy Manager HTTPS Redirect Loop: Break the Cycle with One Check](/guides/nginx-proxy-manager-ssl-help-nginx-proxy-manager-https-redirect-loo-1794652156-5/). For a broader checklist of browser trust failures, [Nginx Proxy Manager SSL Certificate Not Working: When the Browser Still Distrusts It](/guides/nginx-proxy-manager-ssl-help-nginx-proxy-manager-ssl-certificate-no-1794652153-4/) covers the remaining cases.

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

## FAQ

### Why does the handshake fail only on mobile devices?

Mobile clients often have stricter chain requirements and no cached intermediates. Run `openssl s_client -showcerts` and confirm the fullchain includes intermediates. If it does, check whether the mobile device is on a network with a captive portal or a proxy that intercepts TLS.

### Can a wrong SNI value cause an SSL handshake failure?

Yes. If the client sends an SNI hostname that does not match any proxy host, Nginx falls back to the default server block, which may have no certificate or a different one. Verify with `openssl s_client -servername <host>` and compare the returned subject to the expected domain.

### Does Force SSL break the handshake?

Force SSL adds a redirect from HTTP to HTTPS, not a TLS change. It can cause redirect loops when a downstream proxy also terminates TLS, but it does not by itself cause a handshake failure. Disable it temporarily to isolate the fault.

### How do I know if another service is answering on port 443?

Compare the certificate returned by `openssl s_client` with the one shown in the NPM UI. If the subject or issuer differs, another process owns the port. Confirm with `sudo ss -ltnp | grep :443` and check Docker port mappings.

## Escalation

If the handshake fails only in a multi-proxy or containerized environment where several layers terminate TLS, the [diagnostic kit](/diagnostic-kit/) provides a structured capture of listener, chain, and SNI data. For environments that need a second set of eyes on the topology, you can [request a consultation](/#consult).
