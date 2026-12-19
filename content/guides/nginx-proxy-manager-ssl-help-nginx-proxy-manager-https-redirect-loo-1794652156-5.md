---
title: "Nginx Proxy Manager HTTPS Redirect Loop: Find the Second Redirect"
description: "Trace the second redirect behind an Nginx Proxy Manager HTTPS loop, fix it safely, and verify one clean 200 response before closing the ticket."
seo_title: "Nginx Proxy Manager HTTPS Redirect Loop: Trace the Second Redirect"
seo_description: "Trace the second redirect behind an Nginx Proxy Manager HTTPS loop, fix it safely, and verify one clean 200 response before closing the ticket."
keywords:
  - "nginx proxy manager https redirect loop"
date: "2026-11-14T19:23:55+08:00"
publishDate: "2026-11-14T19:23:55+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

A browser that bounces between `http://` and `https://` on a host managed by Nginx Proxy Manager is almost never fighting the proxy itself. The **nginx proxy manager https redirect loop** usually means two layers are both forcing a scheme change: the Force SSL toggle in the proxy host, plus a redirect rule inside the upstream application, a CDN, or an HSTS policy. Each layer is correct on its own; together they disagree about what "already secure" means.

## Quick triage: match the signal to the layer

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Browser shows `ERR_TOO_MANY_REDIRECTS` and the URL alternates http/https | Force SSL on the proxy host plus an app-level HTTPS redirect | `curl -I` against the host and read the `Location` header |
| Loop appears only after enabling HSTS | HSTS header sent over HTTP or a stale `max-age` cached in the browser | Check the response headers and the browser's HSTS state |
| Loop appears only behind Cloudflare or another CDN | CDN SSL mode set to Flexible while origin forces HTTPS | Compare CDN SSL/TLS mode with the origin listener |
| Loop on one host only, other hosts fine | Custom Nginx configuration snippet or app config for that host | Open Advanced > Custom Nginx Configuration for that proxy host |
| Loop with a 301 to the same URL repeatedly | Trailing-slash or port mismatch in the redirect target | Inspect the exact `Location` value, including port and path |
| Loop started after a certificate change | Certificate no longer covers the hostname, so the app redirects to a name that redirects back | Verify the certificate's subject and SAN list |

## Reproduce the loop from the command line

Before touching any setting, capture the redirect chain. This is the single most useful piece of evidence, because it shows which hop is the odd one out.

```bash
# Follow redirects and print every hop with headers
curl -sSIL --max-redirs 10 https://app.example.com/ | grep -Ei '^(HTTP/|location:|strict-transport)'

# Same request over plain HTTP to see what the proxy does first
curl -sSIL --max-redirs 10 http://app.example.com/ | grep -Ei '^(HTTP/|location:)'

# Confirm what the proxy actually serves on the wire
curl -sSI https://app.example.com/ | head -20
```

Read the output as a sequence. A healthy chain is one `301` from HTTP to HTTPS, then a `200`. A loop shows two or more `301`/`302` responses that point at each other. Note the `Location` value exactly: a redirect to `http://app.example.com/` when you requested `https://app.example.com/` is the classic signature of an upstream app that thinks it is behind plain HTTP.

If you have shell access to the Nginx Proxy Manager container, the generated configuration tells you what the proxy is doing:

```bash
docker exec -it nginx-proxy-manager bash
cat /data/nginx/proxy_host/12.conf
nginx -T 2>/dev/null | grep -n -A4 'return 301'
tail -n 100 /data/logs/proxy-host-12_access.log
tail -n 100 /data/logs/proxy-host-12_error.log
```

Replace `12` with the proxy host ID shown in the UI URL when you edit the host. The access log shows the request path and status; the error log shows upstream connection problems. If the access log shows a steady stream of `301` responses for the same path, the loop is happening at the proxy or above it, not in the backend.

## Where the second redirect usually hides

**The upstream application.** Most frameworks have their own HTTPS enforcement: WordPress `siteurl` set to `https://` with a forced SSL plugin, Laravel `URL::forceScheme('https')`, Next.js or Django `SECURE_SSL_REDIRECT`, or an `.htaccess` rule. When the app receives a request it believes is plain HTTP, it redirects to HTTPS. If the proxy then forwards that request again as HTTP, the cycle closes. The fix is to make the app trust the proxy's forwarded headers rather than guess the scheme.

**The proxy host's Force SSL toggle.** In Nginx Proxy Manager, open Hosts > Proxy Hosts, edit the host, and look at the SSL tab. Force SSL adds a `return 301 https://$host$request_uri;` block for HTTP requests. That is correct and should stay on. It only becomes a problem when combined with a second redirect that points back to HTTP.

**HSTS.** A `Strict-Transport-Security` header with a long `max-age` is cached by the browser and cannot be undone by the server. If HSTS was ever served over a plain HTTP response, or the hostname was later moved to a different scheme, the browser will keep upgrading requests. See [Nginx Proxy Manager HSTS Redirect: Stop the HTTP/HTTPS Loop](/guides/nginx-proxy-manager-ssl-help-nginx-proxy-manager-hsts-redirect-1794659716-10/) for the header-level cleanup.

**A CDN in front.** Cloudflare's SSL/TLS mode must be Full or Full (strict) when the origin forces HTTPS. Flexible mode makes the CDN talk to the origin over HTTP, the origin redirects to HTTPS, and the CDN passes that redirect back to the browser, which requests HTTPS again. The loop is entirely between the CDN and the origin.

**A custom snippet.** Advanced > Custom Nginx Configuration on the proxy host can contain a hand-written `rewrite` or `return` rule that conflicts with Force SSL. Check it before assuming the app is at fault.

## Safe repair sequence

Work in this order and change one thing at a time.

1. **Back up the proxy host configuration.** In the UI, open the host and copy the contents of every tab into a text file. From the shell, copy the generated config:

```bash
cp /data/nginx/proxy_host/12.conf /root/proxy_host_12.conf.bak
docker exec nginx-proxy-manager cp /data/nginx/proxy_host/12.conf /data/nginx/proxy_host/12.conf.bak
```

2. **Disable the app-level redirect first.** In the upstream application, stop forcing HTTPS and instead trust the proxy headers. For Nginx-based apps, that means `proxy_set_header X-Forwarded-Proto $scheme;` on the proxy side and `fastcgi_param HTTPS on;` or the framework equivalent on the app side. For WordPress, set `WP_HOME` and `WP_SITEURL` to `https://` and remove any plugin that duplicates the redirect.

3. **Confirm Force SSL is enabled on the proxy host** and that the SSL certificate selected covers the exact hostname. A certificate mismatch can cause the browser to fall back to HTTP and restart the cycle. If the certificate is present but the browser still distrusts it, work through [Nginx Proxy Manager SSL Certificate Not Working: When the Browser Still Distrusts It](/guides/nginx-proxy-manager-ssl-help-nginx-proxy-manager-ssl-certificate-no-1794652153-4/).

4. **Check the CDN SSL mode** if one is in front. Set it to Full (strict) and confirm the origin certificate is valid for the hostname.

5. **Clear browser HSTS state** for the hostname if HSTS was involved. In Chrome, visit `chrome://net-internals/#hsts` and delete the domain under "Delete domain security policies". In Firefox, clear the site's HSTS entry from the site information panel.

6. **Reload Nginx Proxy Manager** so the generated config is rewritten:

```bash
docker exec nginx-proxy-manager nginx -t && docker exec nginx-proxy-manager nginx -s reload
```

### Verification pass condition

The repair is complete when a single request produces exactly one redirect and then a success:

```bash
curl -sSIL --max-redirs 5 http://app.example.com/ | grep -Ei '^(HTTP/|location:)'
```

Pass condition: the first response is `301` with `Location: https://app.example.com/`, the second response is `200`, and there are no further `Location` headers. A browser hard reload should land on the HTTPS URL and stay there. If you still see two redirects, the second one is coming from a layer you have not yet identified; go back to the `curl` output and read the `Location` values again.

### Rollback

If the change makes things worse, restore the backed-up config and reload:

```bash
docker exec nginx-proxy-manager cp /data/nginx/proxy_host/12.conf.bak /data/nginx/proxy_host/12.conf
docker exec nginx-proxy-manager nginx -t && docker exec nginx-proxy-manager nginx -s reload
```

If you edited settings in the UI, revert them in the same tab and save; Nginx Proxy Manager regenerates the config on save. Keep the backup until you have confirmed the pass condition in a browser and from the command line.

## When the loop survives a clean proxy config

If the proxy host is correct, the app is not redirecting, and the CDN is in Full mode, the remaining suspects are DNS pointing at two different origins, a load balancer adding its own redirect, or a second reverse proxy in front of Nginx Proxy Manager. In those environments, capture the full header chain from the edge and compare it with what the origin sees. The [diagnostic kit](/diagnostic-kit/) is built for exactly this kind of multi-layer capture. If you would rather walk through the topology with someone, you can [book a consultation](/#consult).

Related reading: if the loop is accompanied by upstream errors after a restart, see [Nginx Proxy Manager 502 After Restart: Verify the Upstream Resolves](/guides/nginx-proxy-manager-ssl-help-nginx-proxy-manager-502-after-restart-1794659688-2/). If certificate renewal is failing at the same time, [Nginx Proxy Manager Certbot Renewal Failed: A Step-by-Step Diagnosis](/guides/nginx-proxy-manager-ssl-help-nginx-proxy-manager-certbot-renewal-fa-1794659702-6/) covers the renewal path.

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

## FAQ

### Why does the redirect loop only happen in the browser and not with curl?

Browsers cache HSTS policies and 301 responses aggressively, and they also upgrade requests before sending them. `curl` starts fresh each time and does not honor HSTS by default. If `curl` shows one redirect and the browser loops, clear the HSTS entry and the cached redirect for that hostname, then test again in a private window.

### Does Force SSL in Nginx Proxy Manager cause the loop by itself?

No. Force SSL only redirects plain HTTP requests to HTTPS. A loop requires a second redirect that sends the request back to HTTP. That second redirect comes from the upstream app, a CDN SSL mode, a custom snippet, or a stale HSTS policy.

### How do I know whether the loop is at the proxy or the application?

Check the access log at `/data/logs/proxy-host-<id>_access.log`. If you see repeated `301` entries for the same path, the proxy or something above it is redirecting. If you see a single request followed by a `200` from the upstream, the loop is happening in the browser or at the CDN.

### Can a wrong certificate cause a redirect loop?

It can contribute. When the certificate does not match the hostname, the browser may refuse the HTTPS connection and fall back to HTTP, where the proxy redirects to HTTPS again. Verify the certificate covers the exact hostname and that the SSL tab on the proxy host points at the correct certificate before chasing redirect rules.
