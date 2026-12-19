---
title: "Nginx Proxy Manager Certbot Renewal Failed: Diagnose the Renewal Log"
description: "Trace a failed Certbot renewal in Nginx Proxy Manager from the renewal log to the real blocker, then repair, verify, and roll back safely."
seo_title: "Certbot Renewal Failed in Nginx Proxy Manager: Log-First Fix"
seo_description: "Trace a failed Certbot renewal in Nginx Proxy Manager from the renewal log to the real blocker, then repair, verify, and roll back safely."
keywords:
  - "nginx proxy manager certbot renewal failed"
date: "2026-11-16T11:01:43+08:00"
publishDate: "2026-11-16T11:01:43+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

When **nginx proxy manager certbot renewal failed** appears in the UI, the certificate that worked at issue time has stopped being renewable, and the usual root cause is that the HTTP-01 challenge can no longer reach port 80 for that hostname. The second most common cause is a DNS challenge credential that expired or lost its zone permissions. Both leave the same red status line, so the log is the only reliable way to tell them apart.

## Quick triage: match the signal to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Log shows `Timeout during connect` or `Connection refused` on port 80 | Port 80 blocked, proxy host disabled, or DNS no longer points at this server | `curl -I http://your.domain/.well-known/acme-challenge/test` from outside the network |
| Log shows `Invalid response` with a 404 or 301 | HTTP-to-HTTPS redirect or another vhost answering the challenge path | Nginx access log for the challenge request; proxy host Force SSL setting |
| Log shows `DNS problem: NXDOMAIN` or `unauthorized` | DNS challenge record not created, wrong zone, or API token lacks permission | Provider API credentials in the UI and the TXT record in public DNS |
| Log shows `too many failed authorizations` or `rateLimited` | Repeated failures hit Let's Encrypt rate limits | Count of recent attempts; wait for the stated retry window |
| Log shows `Could not bind to port 80` or `address already in use` | Another service holds port 80 on the host | `ss -ltnp | grep ':80'` |
| Renewal succeeds in the log but the browser still shows the old expiry | Nginx not reloaded, or a different certificate is bound to the host | Compare `openssl s_client` output with the certificate list in the UI |

## Read the renewal log before changing anything

Nginx Proxy Manager runs Certbot inside its own container, and the UI status is a summary of that run. Start with the raw output.

```bash
# Nginx Proxy Manager installed via Docker Compose
docker logs nginx-proxy-manager --tail 300 | grep -i -E 'certbot|renew|challenge|error'

# Certbot's own log inside the container
docker exec -it nginx-proxy-manager tail -n 200 /data/logs/letsencrypt.log

# List managed certificates and their expiry
docker exec -it nginx-proxy-manager certbot certificates
```

If you run the project outside Docker, the equivalent paths are `/data/logs/letsencrypt.log` and the Certbot configuration under `/etc/letsencrypt/renewal/`. The renewal configuration file for each certificate records the authenticator (`standalone`, `webroot`, or a DNS plugin), the domains, and the webroot path. That file is the fastest way to confirm which challenge type is actually in use, because the UI can show a DNS challenge while an older HTTP-01 renewal config is still on disk.

Read the last error block, not the first. Certbot retries and prints several attempts; the final `Detail:` line is the one that matters.

## Reproduce the challenge by hand

You cannot fix what you cannot reproduce. For HTTP-01, create a test file and request it from a network outside your own.

```bash
# On the host, create a probe file in the webroot used by the proxy host
mkdir -p /data/custom_ssl/probe
echo ok > /data/custom_ssl/probe/probe.txt

# From an external machine
curl -v http://your.domain/.well-known/acme-challenge/probe.txt
```

A correct setup returns `200` with the body `ok`. A `301` or `302` to HTTPS means the challenge is being redirected before Let's Encrypt can read it, which fails validation. A `404` means the webroot path in the renewal config does not match where the file was written. A connection timeout means the request never reached Nginx at all — check firewall rules, cloud security groups, and whether the DNS A record still points at this server.

For DNS-01, query the TXT record directly while a renewal is running:

```bash
dig +short TXT _acme-challenge.your.domain @1.1.1.1
dig +short TXT _acme-challenge.your.domain @8.8.8.8
```

If the two resolvers disagree, propagation is the problem, not the credential. If neither returns a record, the API call failed silently — see [Cloudflare DNS API fails at TXT validation in Nginx Proxy Manager](/guides/nginx-proxy-manager-ssl-help-nginx-proxy-manager-cloudflare-dns-api-1794659712-9/) and the broader [DNS challenge TXT record rejection guide](/guides/nginx-proxy-manager-ssl-help-nginx-proxy-manager-dns-challenge-fail-1794652160-6/) for the credential and zone-permission checks.

## Repair the specific blocker

Work through the cause you confirmed, not all of them at once.

**Port 80 unreachable.** Confirm nothing else owns the port with `ss -ltnp | grep ':80'`. If Nginx Proxy Manager is the listener, check that the proxy host for the domain is enabled and that its Forward Hostname resolves. A disabled or deleted proxy host removes the server block that answers the challenge. Re-enable it, then retry renewal from the UI.

**Challenge redirected or answered by another vhost.** In the proxy host settings, the Force SSL and HSTS options apply to the whole host. Temporarily disable Force SSL for the affected host, run the renewal, then re-enable it. If a separate web server or default vhost is catching the request, confirm the `server_name` in the generated config under `/data/nginx/proxy_host/` matches the domain exactly.

**Webroot mismatch.** Edit the renewal config so `webroot_path` points at the directory Nginx actually serves for `/.well-known/acme-challenge/`. In the Docker layout that is typically `/data/custom_ssl/` or a path you mounted into the container; the path must exist inside the container, not only on the host.

**DNS credential failure.** Re-enter the API token in the UI, confirm the token has edit rights on the specific zone, and check that the domain is not delegated to a different nameserver than the one the provider's API manages.

**Rate limited.** Stop retrying. Let's Encrypt publishes the exact retry time in the error. Repeated manual attempts extend the lockout. Use the staging endpoint for further testing if you need to iterate.

## Verification pass condition

A renewal is only fixed when all of the following hold:

1. The renewal command exits with `Congratulations, all renewals succeeded` or the UI shows a new expiry date.
2. `docker exec -it nginx-proxy-manager certbot certificates` lists the domain with an expiry more than 60 days out.
3. `openssl s_client -connect your.domain:443 -servername your.domain </dev/null 2>/dev/null | openssl x509 -noout -dates` returns the same expiry as the certificate list.
4. A fresh request to `https://your.domain/` returns the expected backend response, not a 502 or a certificate warning.

If the certificate is renewed but the browser still distrusts it, the problem has moved to the served chain or the bound certificate — see [Nginx Proxy Manager SSL handshake failed](/guides/nginx-proxy-manager-ssl-help-nginx-proxy-manager-ssl-handshake-fail-1794659709-8/) and [SSL certificate not working](/guides/nginx-proxy-manager-ssl-help-nginx-proxy-manager-ssl-certificate-no-1794652153-4/).

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

## Backup and rollback

Before editing renewal configs or proxy host settings, take a copy:

```bash
docker cp nginx-proxy-manager:/data ./npm-data-backup-$(date +%F)
docker cp nginx-proxy-manager:/etc/letsencrypt ./npm-letsencrypt-backup-$(date +%F)
```

If a change makes things worse, restore the directory, restart the container with `docker restart nginx-proxy-manager`, and confirm the previous certificate is still served. Keep the backup until at least one scheduled renewal has completed successfully, since the failure may only surface on the next automatic run rather than during your manual test.

## FAQ

### Why does renewal fail when the initial certificate issued fine?

The initial issue and the renewal use the same challenge, but the environment changed in between: a firewall rule was added, a proxy host was disabled, DNS moved, or a redirect was enabled. Renewal failures are almost always environmental drift, not a Certbot defect.

### Can I renew manually from inside the container?

Yes. Run `docker exec -it nginx-proxy-manager certbot renew --dry-run` first to test without consuming rate limit, then `certbot renew` for the real run. The dry run uses the staging environment and will report the same reachability problems.

### The log says renewal succeeded but the site still shows the old certificate. Why?

Nginx has not reloaded, or a different certificate is bound to that proxy host. Reload with `docker exec nginx-proxy-manager nginx -s reload`, then compare the served certificate expiry against the certificate list. If they still differ, the host is pointing at the wrong certificate entry in the UI.

### Does a 502 error cause renewal to fail?

No. A 502 means the upstream is unreachable, which does not affect the ACME challenge served by Nginx itself. If you see both, treat them as separate faults — start with [502 after restart: verify the upstream resolves](/guides/nginx-proxy-manager-ssl-help-nginx-proxy-manager-502-after-restart-1794659688-2/).

## When the environment is more than one host

If renewals fail only on some domains, or the failure moves between hosts after a restart, the challenge routing is being decided somewhere other than the proxy host you are editing — a load balancer, a CDN in front of port 80, or a second Nginx instance. The [diagnostic kit](/diagnostic-kit/) walks through capturing the challenge request end to end so you can see which hop answers it. If you would rather have the routing reviewed directly, you can [book a consultation](/#consult) and bring the renewal log and the `curl -v` output.
