---
title: "Cloudflare DNS API Fails at TXT Validation in Nginx Proxy Manager"
description: "Diagnose why the Cloudflare DNS API challenge fails TXT validation in Nginx Proxy Manager, then repair credentials, zone scope, and propagation safely."
seo_title: "NPM Cloudflare DNS API TXT Validation Failure: Field Fix"
seo_description: "Diagnose why the Cloudflare DNS API challenge fails TXT validation in Nginx Proxy Manager, then repair credentials, zone scope, and propagation safely."
keywords:
  - "nginx proxy manager cloudflare dns api"
date: "2026-11-17T09:05:20+08:00"
publishDate: "2026-11-17T09:05:20+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

When Nginx Proxy Manager reports that the Cloudflare DNS API challenge failed at TXT validation, the certificate request stops before any certificate is issued. In most cases the API call itself succeeded and the failure is downstream: the TXT record was written to a zone or account the ACME server cannot see, or the credentials file is scoped too narrowly for the record type being created. The **nginx proxy manager cloudflare dns api** path is unforgiving here, because the error message shown in the UI is the same for a bad token, a wrong zone, and a slow DNS propagation.

## Quick triage: match the signal before changing anything

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| `Error determining zone_id: 403` or `Invalid access token` | Token missing `Zone:Zone:Read` or `Zone:DNS:Edit` | Re-read the token permissions in the Cloudflare dashboard |
| `No matching zone found` / `Could not find zone` | Credentials file lists the apex zone, request is for a subdomain, or the zone is on another account | Confirm the zone name in the credentials file matches the registered apex exactly |
| TXT record appears in Cloudflare but validation still fails | Record created in the wrong zone, or CNAME flattening / proxied record interfering | Query the `_acme-challenge` name directly with `dig` against an authoritative nameserver |
| Validation succeeds on retry with no changes | Propagation delay or cached negative answer | Re-run the request after 5-10 minutes and check resolver TTLs |
| Failure only for wildcard hosts (`*.example.com`) | Two TXT records needed at the same name; one overwrote the other | Inspect the `_acme-challenge` name for a single record instead of two |

## Where the failure actually happens

Nginx Proxy Manager runs Certbot inside its container and hands the DNS challenge to the `certbot-dns-cloudflare` plugin. The plugin reads a credentials file, calls the Cloudflare API to locate the zone, creates a `_acme-challenge` TXT record, and then Certbot asks the ACME server to validate it. The UI error you see is Certbot's summary line; the real cause is in the container log.

Open the log first:

```bash
# Docker install
docker logs nginx-proxy-manager 2>&1 | grep -i -A 20 "cloudflare\|acme-challenge\|dns-01"

# Follow live while you click "Save" in the UI
docker logs -f nginx-proxy-manager
```

On a bare-metal or LXC install the equivalent path is usually `/data/logs/letsencrypt-requests.log` inside the install directory, with Certbot's own output under `/var/log/letsencrypt/letsencrypt.log`. Read the last 60 lines of the Certbot log; the plugin prints the API response body, which tells you whether the failure is authentication, zone lookup, or validation.

Then confirm what actually exists in DNS. Query the authoritative nameserver, not your local resolver:

```bash
dig +short TXT _acme-challenge.example.com @1.1.1.1
dig +short TXT _acme-challenge.example.com @ns1.cloudflare.com
```

If the record is absent from both, the plugin never created it and the problem is credentials or zone scope. If it exists at the authoritative server but not at the resolver, you are looking at propagation timing. If it exists but contains a stale value, a previous failed run left a record behind.

## Confirm the credentials file and zone scope

In Nginx Proxy Manager, DNS credentials are stored as a file you paste into the Custom Certificate or SSL tab, typically at `/data/cloudflare.ini` inside the container. The file must contain a token or global key and nothing else that the plugin cannot parse:

```ini
dns_cloudflare_api_token = <token-value>
```

Three checks matter more than anything else:

1. **Permissions.** The token needs `Zone:Zone:Read` and `Zone:DNS:Edit` for the specific zone. A token scoped to a single zone will fail with a zone lookup error when the request targets a different zone.
2. **Zone name.** The plugin derives the zone from the hostname. If your proxy host is `app.example.com` and the credentials are restricted to `example.com`, that is correct. If the token is restricted to `sub.example.com` while the request is for `app.sub.example.com`, the lookup can fail.
3. **File hygiene.** Trailing spaces, Windows line endings, or a second key line left over from an earlier attempt will break parsing. Re-paste the file rather than editing in place.

If the log shows a 403 from the Cloudflare API, the token is the problem, not DNS. If it shows a successful record creation followed by a validation timeout, move to the propagation checks below.

## Repair steps in a safe order

Work through these in sequence and stop as soon as validation passes. Changing several things at once makes the next failure harder to read.

1. **Back up the current state.** Copy the credentials file and export the proxy host settings before editing:

```bash
docker cp nginx-proxy-manager:/data/cloudflare.ini ./cloudflare.ini.bak
docker exec nginx-proxy-manager cat /data/nginx/proxy_host/1.conf > proxy_host_1.conf.bak
```

2. **Fix the token, not the DNS.** Create a new Cloudflare API token with `Zone:Zone:Read` and `Zone:DNS:Edit` for the exact zone, paste it into the credentials file, and save. Do not reuse a token you cannot verify the scope of.
3. **Clear stale challenge records.** Delete any leftover `_acme-challenge` TXT records for the hostname in the Cloudflare dashboard. A stale record with the wrong value is a common cause of repeated validation failures.
4. **Retry the certificate request.** Request the certificate again from the SSL tab. Watch `docker logs -f nginx-proxy-manager` while it runs.
5. **If validation still times out**, wait for the negative cache to expire and retry once. Do not loop retries; repeated failures can hit Cloudflare API rate limits.

### Verification pass condition

The repair is complete when the Certbot log shows `The dry run was successful` or the certificate appears in the SSL tab with a valid expiry date, and `dig +short TXT _acme-challenge.example.com @ns1.cloudflare.com` returns the expected token value during the run. Confirm the served certificate matches the hostname:

```bash
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null | openssl x509 -noout -subject -dates
```

### Rollback

If the new token or credentials file makes things worse, restore the backup and restart the container:

```bash
docker cp ./cloudflare.ini.bak nginx-proxy-manager:/data/cloudflare.ini
docker restart nginx-proxy-manager
```

Existing certificates are not removed by a credentials rollback, so users are not locked out while you diagnose.

## Related failures worth checking

A TXT validation failure is often the first symptom of a broader DNS challenge problem. If the log shows the record was created but never validated, the steps in [Nginx Proxy Manager DNS Challenge Failed: Fix the TXT Record Rejection](/guides/nginx-proxy-manager-ssl-help-nginx-proxy-manager-dns-challenge-fail-1794652160-6/) cover the record-level checks in more depth. If the certificate issues but browsers still warn, see [Nginx Proxy Manager SSL Certificate Not Working: When the Browser Still Distrusts It](/guides/nginx-proxy-manager-ssl-help-nginx-proxy-manager-ssl-certificate-no-1794652153-4/). And if renewal fails later with a different error, [Nginx Proxy Manager Certbot Renewal Failed: A Step-by-Step Diagnosis](/guides/nginx-proxy-manager-ssl-help-nginx-proxy-manager-certbot-renewal-fa-1794659702-6/) walks through the renewal log.

For environments with multiple proxies, split-horizon DNS, or a Cloudflare account shared across teams, the checks in the [diagnostic kit](/diagnostic-kit/) help isolate which layer is failing before you touch production credentials. If you need a second pair of eyes on a stubborn setup, you can [book a consultation](/#consult).

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

## FAQ

### Why does the Cloudflare DNS API challenge fail at TXT validation when the record exists?

Because the ACME server queries authoritative nameservers, not the Cloudflare dashboard. A record that exists in the dashboard but was created in the wrong zone, or is still propagating, will fail validation. Query `_acme-challenge` directly against `ns1.cloudflare.com` to confirm what the ACME server sees.

### Can I use a Cloudflare global API key instead of a scoped token?

Yes, the plugin accepts `dns_cloudflare_email` and `dns_cloudflare_api_key`, but a scoped token is safer and easier to audit. If you use a global key, confirm the account email matches the zone owner exactly; a mismatch produces the same zone lookup error as a bad token.

### Why does validation pass for a single host but fail for a wildcard certificate?

Wildcard requests need two TXT records at the same `_acme-challenge` name, one for the base domain and one for the wildcard. If the plugin or a manual cleanup leaves only one record, validation fails. Check that both values are present during the run.

### How long should I wait before retrying after a TXT validation failure?

Wait at least five minutes, and up to the TTL of any cached negative answer, before retrying. Retrying immediately usually reproduces the same failure and can consume Cloudflare API rate limits. If the record is visible at the authoritative nameserver, a single retry after the wait is usually enough.
