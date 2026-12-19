---
title: "Nginx Proxy Manager HSTS Redirect: Break the Loop Without Locking Users Out"
description: "Trace an HSTS redirect loop in Nginx Proxy Manager, find the second redirect source, and roll back safely if browsers cache the policy."
seo_title: "Nginx Proxy Manager HSTS Redirect Loop: Diagnose and Roll Back"
seo_description: "Trace an HSTS redirect loop in Nginx Proxy Manager, find the second redirect source, and roll back safely if browsers cache the policy."
keywords:
  - "nginx proxy manager hsts redirect"
date: "2026-11-17T10:01:43+08:00"
publishDate: "2026-11-17T10:01:43+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

A browser that bounces between `http://` and `https://` on a host served by Nginx Proxy Manager is almost always reacting to two redirect rules that disagree: the proxy host's own Force SSL setting and a second redirect coming from the upstream application, a Cloudflare rule, or a leftover HSTS header. The **nginx proxy manager hsts redirect** problem matters because once a browser caches `Strict-Transport-Security`, it stops offering the HTTP fallback at all, so the loop can look permanent even after you fix the server.

## What an HSTS redirect loop actually looks like

Three signals usually appear together. First, the address bar flickers between schemes or settles on `ERR_TOO_MANY_REDIRECTS`. Second, the Network panel shows a chain of `301` or `308` responses, often alternating between the proxy and the backend. Third, and most telling, the browser refuses to load the plain HTTP URL at all, which means an HSTS policy is already cached for that hostname.

In Nginx Proxy Manager, the Force SSL toggle on a proxy host writes a redirect into the generated host file. If the upstream app also redirects to HTTPS, or if a CDN in front of the proxy redirects again, the two rules can point at each other. HSTS does not create the loop by itself; it removes your ability to test the HTTP leg, which makes diagnosis harder.

## Quick triage

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| `ERR_TOO_MANY_REDIRECTS` on a host with Force SSL enabled | Upstream app also redirects to HTTPS, or redirects back to HTTP | `curl -I` against the proxy and against the upstream port directly |
| Browser will not load `http://host` at all, even after disabling Force SSL | HSTS cached in the browser from an earlier response | `chrome://net-internals/#hsts` or `curl -sI https://host` for the header |
| Loop appears only through Cloudflare, not on a direct IP test | Cloudflare "Always Use HTTPS" plus proxy Force SSL plus app redirect | Compare response headers with and without the orange cloud |
| Loop started after a certificate change | Old host file still loaded, or a stale `return 301` in a custom location | `nginx -T` output for the host and the NPM access log |
| Redirect chain ends in 502 instead of a loop | Upstream unreachable after the redirect hop | Check the upstream port and container state |

## Reproduce the chain before changing anything

Work from the outside in. Start with the public hostname, then test the proxy directly, then the upstream. Nginx Proxy Manager stores generated host files under `/data/nginx/proxy_host/` inside the container, which maps to the `data` volume on the host. Access and error logs live in `/data/logs/`.

```bash
# 1. Follow the public redirect chain, showing each hop
curl -sIL --max-redirs 10 https://app.example.com | grep -Ei '^(HTTP/|location:|strict-transport)'

# 2. Test the proxy container directly, bypassing DNS and CDN
curl -sI -H 'Host: app.example.com' http://127.0.0.1:80 | head -20

# 3. Test the upstream application on its real port
curl -sI http://127.0.0.1:8080/ | head -20

# 4. Inspect the generated config for the host
sudo docker exec nginx-proxy-manager nginx -T 2>/dev/null | grep -n -A5 -B5 'app.example.com'
```

If step 1 shows `301` to HTTPS and step 3 shows `301` back to HTTP, you have found the disagreement. If step 1 shows a `Strict-Transport-Security` header with a long `max-age`, note the value; you will need it for the rollback section.

Check the NPM access log for the repeating pattern:

```bash
sudo docker exec nginx-proxy-manager tail -n 50 /data/logs/proxy-host-*.access.log
```

A loop shows as alternating `GET / HTTP/1.1" 301` entries from the same client within milliseconds.

## Fix the redirect conflict in the right order

1. Decide which layer owns the redirect. In most setups the proxy should own it, and the application should serve plain HTTP on its internal port. Disable any HTTPS redirect inside the app (WordPress `siteurl`, Laravel `forceScheme`, Nextcloud `overwriteprotocol`, and similar settings).
2. In Nginx Proxy Manager, open **Hosts → Proxy Hosts**, edit the host, and confirm **Force SSL** is on and **HTTP/2 Support** is set as intended. Save.
3. If a CDN sits in front, turn off its own HTTPS redirect (Cloudflare: **SSL/TLS → Edge Certificates → Always Use HTTPS**) so only one layer redirects. Keep the CDN SSL mode on **Full (strict)** so it validates the origin certificate.
4. If you previously added a custom `return 301` in the **Advanced** tab, remove it. The Force SSL toggle already generates the redirect, and a second one in the same server block causes the loop.
5. Reload and re-run the `curl -sIL` chain from the previous section.

If the redirect chain is clean but the browser still refuses HTTP, the problem is cached HSTS, not the server. See the rollback section.

## Verification pass condition

The fix is verified when all of the following are true:

- `curl -sIL https://app.example.com` returns exactly one `301` to HTTPS followed by a `200`, with no second `Location` header pointing back to HTTP.
- `curl -sI -H 'Host: app.example.com' http://127.0.0.1:80` returns a single `301` to the HTTPS URL.
- The upstream on its internal port returns `200` with no `Location` header.
- A fresh browser profile (or a private window with HSTS cleared) loads the site without a redirect warning.

If the chain still loops after these checks, the second redirect is coming from somewhere you have not inspected yet — a second proxy host matching the same domain, a `.well-known` location block, or an upstream load balancer. The [HTTPS redirect loop guide](/guides/nginx-proxy-manager-ssl-help-nginx-proxy-manager-https-redirect-loo-1794652156-5/) walks through isolating that second hop.

## Back up and roll back HSTS safely

HSTS is the part that can lock users out. Before you touch headers, capture the current state:

```bash
# Back up the NPM data directory (adjust the volume path)
sudo tar czf ~/npm-backup-$(date +%F).tar.gz /path/to/nginx-proxy-manager/data

# Record the current HSTS header, if any
curl -sI https://app.example.com | grep -i strict-transport-security
```

If you need to roll back a policy that is already cached in browsers, lowering `max-age` on the server does not help existing visitors — they keep the old value until it expires. Options, in order of preference:

1. Serve the site over HTTPS correctly and wait out the `max-age`. Short values (300–3600 seconds) expire quickly; a one-year value does not.
2. If the host is genuinely broken, move it to a new hostname and redirect the old one once the policy expires.
3. For internal testing, clear the policy locally: in Chrome, `chrome://net-internals/#hsts` → **Delete domain security policies**; in Firefox, clear `SiteSecurityServiceState.txt` in the profile directory.

To restore the NPM configuration, stop the container, extract the backup over the data volume, and start it again. Confirm with `nginx -T` that the host file matches what you expect before declaring the rollback complete.

If the certificate itself is the problem behind the redirect — for example, the browser distrusts the origin after the redirect — the [SSL certificate troubleshooting guide](/guides/nginx-proxy-manager-ssl-help-nginx-proxy-manager-ssl-certificate-no-1794652153-4/) covers chain and trust checks. For environments with multiple proxies, CDNs, or load balancers, the [diagnostic kit](/diagnostic-kit/) provides a structured way to map every redirect hop before you change config. If you would rather have the chain traced with you, [book a session](/#consult).

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

## FAQ

### Does enabling Force SSL in Nginx Proxy Manager add HSTS automatically?

No. Force SSL only writes a `301` redirect from HTTP to HTTPS in the generated host file. HSTS is a separate response header that must be added explicitly, usually through the Advanced tab or a custom snippet. That separation is why a loop can exist with no HSTS header at all.

### Why does my browser still redirect to HTTPS after I disabled Force SSL?

The browser has cached an HSTS policy for that hostname from an earlier response. Until the `max-age` expires, it will upgrade the request before it reaches your server. Clear the policy locally with `chrome://net-internals/#hsts` or test in a fresh profile to confirm the server is now behaving.

### Can a Cloudflare redirect cause a loop with Nginx Proxy Manager?

Yes. If Cloudflare's "Always Use HTTPS" is on and the origin app also redirects to HTTP, the two rules can bounce the request. Disable one of them — normally the CDN redirect — and keep the CDN SSL mode on Full (strict) so the origin certificate is still validated.

### Where are the Nginx Proxy Manager redirect rules stored?

In the generated host files under `/data/nginx/proxy_host/` inside the container, which map to the `data` volume on the host. Run `nginx -T` inside the container to print the active configuration, including any `return 301` lines from the Advanced tab, before editing anything by hand.
