---
title: "Nginx Proxy Manager SSL Certificate Not Working: Browser Still Warns"
description: "Trace why Nginx Proxy Manager serves a certificate your browser still rejects: chain, hostname, date, and renewal checks with safe rollback steps."
seo_title: "Nginx Proxy Manager SSL Certificate Not Working: Trust Checks"
seo_description: "Trace why Nginx Proxy Manager serves a certificate your browser still rejects: chain, hostname, date, and renewal checks with safe rollback steps."
keywords:
  - "nginx proxy manager ssl certificate not working"
date: "2026-11-14T19:23:55+08:00"
publishDate: "2026-11-14T19:23:55+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

A browser warning on a host you just secured usually means the certificate being served is not the one you think you issued. When **nginx proxy manager ssl certificate not working** shows up as `NET::ERR_CERT_AUTHORITY_INVALID`, `ERR_CERT_COMMON_NAME_INVALID`, or a plain "Not secure" label, the most common root cause is a mismatch between the certificate attached to the Proxy Host and the certificate Nginx actually loads — often an old Let's Encrypt cert, a self-signed default, or a hostname that was never included in the request.

## Quick triage: match the symptom to the first check

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| `ERR_CERT_AUTHORITY_INVALID` on every browser | Incomplete chain or self-signed `default` cert served | `openssl s_client -connect host:443 -servername host` and inspect the issuer |
| `ERR_CERT_COMMON_NAME_INVALID` | Certificate issued for a different name (apex vs `www`, or old domain) | Compare SAN list against the URL in the address bar |
| Warning only on some devices or networks | Stale cached cert, or an intermediate proxy terminating TLS | Test from a second network and check `curl -vI https://host` |
| Cert valid in NPM UI but browser still warns | Proxy Host still points at the previous certificate ID | Open Proxy Host → SSL tab and confirm the selected certificate |
| Renewal date passed, browser warns again | Certbot renewal failed silently | `docker logs nginx-proxy-manager` filtered for `certbot` and `renew` |
| Works on HTTP, fails only on HTTPS | Port 443 not published, or redirect loop | `ss -lntp` on the host and the Force SSL toggle |

## Confirm what is actually being served

Before touching the UI, establish ground truth from outside the container. The certificate the browser sees is whatever Nginx returns on port 443 for that SNI name — not necessarily what the admin panel lists.

```bash
# What certificate is served for this hostname?
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates -ext subjectAltName

# Full chain as presented (look for the intermediate after the leaf)
openssl s_client -connect example.com:443 -servername example.com -showcerts </dev/null 2>/dev/null | grep -E 's:|i:'

# Quick header and TLS check from the command line
curl -vI https://example.com 2>&1 | grep -Ei 'SSL|certificate|subject|issuer|HTTP/'
```

Read the output in this order:

1. **Subject and SAN.** The hostname in the address bar must appear in `subjectAltName`. A cert for `example.com` does not cover `www.example.com` unless it is listed.
2. **Issuer.** Let's Encrypt issuers should read `R3`, `E1`, or a similar intermediate name. `self signed` or `Nginx Proxy Manager` means the default snake-oil cert is being served.
3. **Dates.** `notAfter` in the past means renewal failed; see the renewal section below.
4. **Chain depth.** A leaf followed by no intermediate causes `ERR_CERT_AUTHORITY_INVALID` on Android and some curl builds even though desktop Chrome may tolerate it.

On the Docker host, confirm the container is actually loading the file you expect:

```bash
docker exec nginx-proxy-manager ls -l /data/nginx/proxy_host/
docker exec nginx-proxy-manager nginx -T 2>/dev/null | grep -A4 'ssl_certificate'
docker logs --tail 200 nginx-proxy-manager 2>&1 | grep -Ei 'certbot|renew|error|emerg'
```

The `nginx -T` dump shows the exact `ssl_certificate` and `ssl_certificate_key` paths per server block. If a Proxy Host block points at `/etc/letsencrypt/live/npm-3/fullchain.pem` while the UI shows certificate ID 7, the UI and the loaded config have diverged — usually because the host was edited but Nginx was not reloaded, or the edit failed validation.

## Fix the binding, not the certificate

Most "certificate not working" reports are binding problems. Work through these in order and reload after each change.

1. **Re-select the certificate on the Proxy Host.** Open Nginx Proxy Manager → Hosts → Proxy Hosts → Edit → SSL tab. Confirm the SSL Certificate dropdown names the certificate whose domains match the host. Save, then wait for the "Nginx reloaded" confirmation.
2. **Check the certificate's domain list.** Go to SSL Certificates and open the entry. If the Domains field lists only `example.com` but you browse `www.example.com`, either reissue with both names or add a separate host.
3. **Force SSL and HTTP/2.** With Force SSL enabled, plain HTTP should 301 to HTTPS. If you get a redirect loop instead, the upstream or a CDN is also redirecting — the fix is covered in [Nginx Proxy Manager HTTPS Redirect Loop: Break the Cycle with One Check](/guides/nginx-proxy-manager-ssl-help-nginx-proxy-manager-https-redirect-loo-1794652156-5/).
4. **Confirm port publishing.** `docker ps` should show `0.0.0.0:443->443/tcp`. If 443 is mapped to a different host port, clients hit whatever else owns 443.
5. **Clear the client side.** Browsers cache certificate state aggressively. Test in a private window, or run `curl` from a machine that has never visited the host.

If the handshake itself fails before any certificate is presented, the problem is lower in the stack — see [Nginx Proxy Manager SSL Handshake Failed: When the Certificate Exists but the Browser Still Distrusts It](/guides/nginx-proxy-manager-ssl-help-nginx-proxy-manager-ssl-handshake-fail-1794659709-8/).

## When renewal is the real cause

A certificate that worked for 60 days and then warns is almost always an expired cert. Let's Encrypt certificates last 90 days and NPM renews them on a schedule; a failed renewal leaves the old file in place until it expires.

Check the renewal state:

```bash
docker exec nginx-proxy-manager ls -l /etc/letsencrypt/live/
docker exec nginx-proxy-manager cat /etc/letsencrypt/renewal/*.conf 2>/dev/null | head -40
docker logs nginx-proxy-manager 2>&1 | grep -i 'renew' | tail -30
```

Common renewal blockers: port 80 no longer reachable for the HTTP-01 challenge, a DNS record pointing elsewhere, or an API token that expired for DNS-01. If the log shows `Timeout during connect` or `Invalid response`, the challenge path is broken; if it shows TXT record errors, work through [Nginx Proxy Manager DNS Challenge Failed: Fix the TXT Record Rejection](/guides/nginx-proxy-manager-ssl-help-nginx-proxy-manager-dns-challenge-fail-1794652160-6/). For a full walkthrough of the renewal pipeline, see [Nginx Proxy Manager Certbot Renewal Failed: A Step-by-Step Diagnosis](/guides/nginx-proxy-manager-ssl-help-nginx-proxy-manager-certbot-renewal-fa-1794659702-6/).

## Verification pass condition

Treat the fix as complete only when all of these hold from a machine outside your LAN:

- `openssl s_client -connect host:443 -servername host` returns `Verify return code: 0 (ok)`.
- The `subjectAltName` list contains the exact hostname you typed.
- `notAfter` is at least 30 days in the future.
- `curl -sI https://host` returns a 2xx/3xx with no certificate warning, and `curl -sI http://host` returns a 301 to HTTPS.
- A private browser window loads the site with no interstitial.

If any check fails, do not declare victory based on the NPM UI alone — the UI reflects intent, not what Nginx serves.

## Backup and rollback

Before editing certificates or Proxy Hosts, snapshot the data volume:

```bash
docker run --rm -v nginx-proxy-manager_data:/data -v "$PWD":/backup alpine \
  tar czf /backup/npm-data-$(date +%F-%H%M).tgz -C /data .
```

To roll back, stop the container, restore the archive into the volume, and start it again:

```bash
docker stop nginx-proxy-manager
docker run --rm -v nginx-proxy-manager_data:/data -v "$PWD":/backup alpine \
  sh -c 'rm -rf /data/* && tar xzf /backup/npm-data-YYYY-MM-DD-HHMM.tgz -C /data'
docker start nginx-proxy-manager
```

Keep the previous certificate files until the new one verifies. If a reissue fails mid-way, restoring the volume returns the last known-good config and certs in one step.

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

## FAQ

### Why does the browser still warn after I issued a new certificate?

The Proxy Host is still bound to the old certificate ID, or Nginx has not reloaded. Open the Proxy Host's SSL tab, re-select the new certificate, save, and confirm the reload message. Then re-run the `openssl s_client` check to see which file is actually served.

### Can a valid certificate still trigger a trust error on mobile?

Yes. Android and older iOS builds reject chains missing an intermediate certificate, and some corporate Wi-Fi networks inject their own root. Test on cellular data; if the warning disappears, the network is intercepting TLS, not NPM.

### How do I know whether the problem is the certificate or the proxy config?

If `openssl s_client` returns a valid chain for the right hostname but the site still fails, the certificate is fine and the issue is upstream — a 502, a redirect loop, or a wrong port. Check the Nginx error log at `/data/logs/` inside the container.

### Does Force SSL break the HTTP-01 renewal challenge?

It can. Force SSL redirects port 80 to 443, and Let's Encrypt follows redirects only if the target is reachable. If renewal fails after enabling Force SSL, temporarily disable it, renew, then re-enable.

## When to escalate

If the checks above pass but the warning persists across networks and devices, the environment likely has a second TLS terminator — a CDN, load balancer, or corporate proxy — between the client and NPM. Map the full path before changing more settings; the [diagnostic kit](/diagnostic-kit/) is built for exactly this layered case. If you would rather walk through it with someone, [book a session](/#consult) and bring the `openssl` output and the `nginx -T` dump.
