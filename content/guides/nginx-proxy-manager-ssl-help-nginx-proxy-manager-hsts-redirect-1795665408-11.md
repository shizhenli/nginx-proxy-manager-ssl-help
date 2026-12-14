---
title: "Nginx Proxy Manager HSTS Redirect: When HTTPS Bounces Back to HTTP"
description: "Stop the HTTP/HTTPS redirect loop in Nginx Proxy Manager caused by HSTS. Follow these checks to diagnose and restore the expected https redirect."
seo_title: "Fix Nginx Proxy Manager HSTS Redirect Loop"
seo_description: "Stop the HTTP/HTTPS redirect loop in Nginx Proxy Manager caused by HSTS. Follow these checks to diagnose and restore the expected https redirect."
keywords:
  - "nginx proxy manager hsts redirect"
date: 2026-12-14T11:02:03+08:00
publishDate: 2026-12-14T11:02:03+08:00
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

You set up a self-hosted service behind Nginx Proxy Manager, but now the browser bounces between HTTP and HTTPS until it reports too many redirects.

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

## Check the HSTS setting first

Open the proxy host in NPM and go to the SSL tab. If HSTS is enabled, note the subdomains option. When HSTS is on and the upstream service also forces HTTPS, the two redirects can fight. Temporarily disable HSTS and save. If the loop stops, HSTS was part of the cause.

## Inspect the redirect chain

Use curl to see each hop without the browser cache:

```
curl -I -L --max-redirs 5 http://your-service.example.com
```

Look at the Location headers. A healthy chain goes HTTP to HTTPS once, then returns 200. If you see HTTPS to HTTP to HTTPS, the upstream is redirecting back. Check the service's own configuration for a forced HTTPS or canonical URL setting that points to HTTP.

## Verify the expected outcome

After adjusting HSTS or the upstream redirect, run the curl command again. You should see a single 301 or 308 from HTTP to HTTPS, followed by 200. In the browser, clear HSTS for the site or use a private window, then load the HTTP URL. It should land on HTTPS and stay there. This confirms the https redirect loop is resolved.

## Rollback and recovery

If changes make the site unreachable, re-enable HSTS in NPM and restore the previous upstream redirect rule. Keep a note of the original settings before editing. For persistent cases, [ask for help](/#consult) with the curl output. A controlled diagnosis of your **nginx proxy manager hsts redirect** setup prevents repeated loops.
