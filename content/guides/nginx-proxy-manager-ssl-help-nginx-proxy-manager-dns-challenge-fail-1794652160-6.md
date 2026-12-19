---
title: "Nginx Proxy Manager DNS Challenge Failed: Fix the TXT Rejection"
description: "Diagnose why Nginx Proxy Manager's DNS challenge fails TXT validation, then repair the record, verify propagation, and roll back safely."
seo_title: "Nginx Proxy Manager DNS Challenge Failed: TXT Record Fix Steps"
seo_description: "Diagnose why Nginx Proxy Manager's DNS challenge fails TXT validation, then repair the record, verify propagation, and roll back safely."
keywords:
  - "nginx proxy manager dns challenge failed"
date: "2026-11-15T18:43:25+08:00"
publishDate: "2026-11-15T18:43:25+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

When Nginx Proxy Manager reports **nginx proxy manager dns challenge failed**, the Let's Encrypt validation server could not read the `_acme-challenge` TXT record it expected. In most cases the record was never published where public resolvers look, or it was published with the wrong name, wrong value, or stale TTL. The certificate request itself is rarely the problem; the DNS path is.

## Quick triage: match the error to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| `NXDOMAIN` or `no TXT record found` in the error | Record not created, or created on the wrong zone | Query `_acme-challenge.<domain>` against `1.1.1.1` and `8.8.8.8` |
| `Incorrect TXT record` with a value shown | Stale or duplicate TXT value still cached | Compare returned value with the token in the NPM log |
| Works for `example.com`, fails for `*.example.com` | Wildcard and apex share one name; only one value returned | Query the name repeatedly and check for two TXT answers |
| Failure only on a subdomain | Delegated zone or CNAME at the challenge name | Run `dig` with `+trace` from the parent zone |
| API credentials rejected before any TXT appears | Provider token scope, zone ID, or IP allowlist | Check the provider API response in the NPM container log |
| Intermittent success, then failure on renewal | TTL too long or old record not cleaned up | Inspect record TTL and leftover `_acme-challenge` entries |

## Where the failure actually happens

Nginx Proxy Manager delegates DNS challenges to Certbot and a provider plugin. The sequence is: NPM asks the plugin to create a TXT record, the plugin calls the provider API, Let's Encrypt queries authoritative nameservers, and only then is the record removed. A failure at any step surfaces as the same red banner in the UI, so read the container log first.

On a Docker install, the log lives in the container:

```bash
docker logs nginx-proxy-manager --tail 200 2>&1 | grep -i -E "acme|txt|dns|challenge"
```

On a bare-metal or LXC install using the official installer, check the service journal and the Certbot logs:

```bash
journalctl -u npm -n 200 --no-pager | grep -i acme
ls -l /var/log/letsencrypt/
tail -n 100 /var/log/letsencrypt/letsencrypt.log
```

Then query the record the way Let's Encrypt does, from a public resolver rather than your own LAN DNS:

```bash
dig +short TXT _acme-challenge.example.com @1.1.1.1
dig +short TXT _acme-challenge.example.com @8.8.8.8
dig +trace _acme-challenge.example.com
```

If both resolvers return nothing while your provider dashboard shows the record, the record is on the wrong zone, proxied, or still inside the provider's propagation window. If they return a value that differs from the token in the log, an old record is still live.

## Repair the TXT record path

Work from the outside in. Each step is reversible.

1. Confirm the domain's authoritative nameservers with `dig NS example.com`. If they are not the provider you configured in NPM, the plugin is writing to a zone nobody reads.
2. In the provider dashboard, delete any leftover `_acme-challenge` TXT records for the domain and each subdomain you are requesting. Duplicate values are the single most common cause of a rejected challenge on wildcard certificates.
3. Set the record TTL to the lowest value the provider allows (often 60 or 120 seconds) before retrying. Long TTLs keep a removed value alive past the validation window.
4. If the challenge name is a CNAME to another zone, either remove the CNAME or make sure the plugin writes to the CNAME target. Certbot follows CNAMEs, but only if the target zone is the one the plugin controls.
5. In NPM, open **SSL Certificates**, edit the certificate, and re-enter the credentials. For Cloudflare, use an API token scoped to `Zone:DNS:Edit` for the specific zone rather than a global key. If the provider API itself is rejecting the call, the [Cloudflare DNS API validation walkthrough](/guides/nginx-proxy-manager-ssl-help-nginx-proxy-manager-cloudflare-dns-api-1794659712-9/) covers the token and zone-ID checks in order.
6. Retry the certificate request once, then watch the log rather than clicking repeatedly. Repeated attempts create overlapping TXT records and make the next failure harder to read.

If the provider is not the problem and the record appears correctly from public resolvers, the failure may be on the ACME side of the transaction. The [Certbot renewal diagnosis guide](/guides/nginx-proxy-manager-ssl-help-nginx-proxy-manager-certbot-renewal-fa-1794659702-6/) walks through account, rate-limit, and challenge-type checks.

## Verification pass condition

Treat the repair as complete only when all of the following are true:

- `dig +short TXT _acme-challenge.example.com @1.1.1.1` and the same query against `8.8.8.8` return the identical value.
- The value matches the token printed in the NPM or Certbot log for the current attempt.
- The NPM certificate entry shows an expiry date in the future and the status is no longer "failed".
- `openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null | openssl x509 -noout -dates -subject` shows the new certificate dates.
- A browser request to the host returns HTTPS without a certificate warning.

If the certificate is issued but the browser still refuses it, the problem has moved from DNS to trust chain or proxy configuration; the [SSL handshake troubleshooting guide](/guides/nginx-proxy-manager-ssl-help-nginx-proxy-manager-ssl-handshake-fail-1794659709-8/) covers that stage.

## Backup and rollback

Before changing credentials or records, capture the current state so you can return to it.

```bash
# Back up the NPM data volume (Docker install)
docker run --rm -v npm_data:/data -v "$PWD":/backup alpine \
  tar czf /backup/npm-data-$(date +%F).tar.gz -C /data .

# Record current DNS state for the challenge name
dig TXT _acme-challenge.example.com @1.1.1.1 > acme-before.txt
```

For a bare-metal install, archive `/data` and `/etc/letsencrypt` together. If the retry makes things worse, restore the archive, restart the service, and revert the provider API token to the previous one. Deleting the failed certificate entry in NPM is safe once you have the backup; it does not remove the proxy host configuration.

## FAQ

### Why does the DNS challenge fail only for wildcard certificates?

A wildcard request and the apex request both use the name `_acme-challenge.example.com`. Let's Encrypt expects two TXT values at that name at the same time. If your provider or plugin overwrites the first value instead of adding a second, one validation always fails. Confirm with `dig TXT` that two answers are returned during the attempt.

### Can I use a CNAME for `_acme-challenge`?

Yes, but the plugin must write to the CNAME target zone. If the CNAME points to a zone your API token cannot edit, the record never appears. Remove the CNAME or scope the token to the target zone.

### How long should I wait before retrying?

Wait until public resolvers return the expected value or nothing at all, whichever matches your intended state. With a 60-second TTL this is usually a few minutes. Retrying while an old value is still cached produces the "incorrect TXT record" error again.

### The log shows success but the UI still says failed

Refresh the certificate list; NPM caches the last status. If it persists, check that the certificate file exists under `/etc/letsencrypt/live/` and that the proxy host is bound to the new certificate ID.

## When the simple checks are not enough

Split-horizon DNS, multiple providers for one domain, and delegated subzones all break the assumption that one plugin controls the whole zone. If the record looks correct from your network but not from public resolvers, run the checks in the [diagnostic kit](/diagnostic-kit/) before changing credentials again. For environments where the DNS path cannot be simplified, a short review of the zone layout and token scopes is usually faster than repeated retries; you can request one through the [consultation form](/#consult).

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")
