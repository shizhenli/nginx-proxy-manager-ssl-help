---
title: "Nginx Proxy Manager Redirect Loop HTTPS: Isolate the Scheme Mismatch"
description: "Browser bouncing between HTTP and HTTPS? Learn how to isolate the scheme mismatch causing an nginx proxy manager redirect loop https and restore normal access."
seo_title: "Nginx Proxy Manager Redirect Loop HTTPS: Fix Scheme Mismatch"
seo_description: "Browser bouncing between HTTP and HTTPS? Learn how to isolate the scheme mismatch causing an nginx proxy manager redirect loop https and restore normal access."
keywords:
  - "nginx proxy manager redirect loop https"
date: 2026-12-03T11:02:07+08:00
publishDate: 2026-12-03T11:02:07+08:00
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

You are running Nginx Proxy Manager in front of a self-hosted service, and the browser keeps bouncing between HTTP and HTTPS until it reports too many redirects. This is a classic **nginx proxy manager redirect loop https** scenario, and it usually comes down to a scheme mismatch between NPM and your backend.

## Check the Forwarded Scheme

Open the proxy host in NPM and go to the Advanced tab. Look for any custom location block that sets `proxy_set_header X-Forwarded-Proto`. If it is hardcoded to `http` while your backend expects `https`, the backend will keep issuing redirects to HTTPS, and NPM will keep forwarding them as HTTP. The result is a loop. The correct value is usually `$scheme`, which passes the original scheme through.

## Check the Backend Redirect Rules

If your backend application has a setting like “force HTTPS” or a base URL, verify it matches the scheme NPM actually uses. A backend configured for HTTPS behind an HTTP-only NPM connection will redirect endlessly. Temporarily disable the backend’s forced HTTPS redirect and see if the loop stops. If it does, the mismatch is confirmed.

## Verification Test

Use curl to request the site without following redirects: `curl -I http://yourdomain.com`. You should see a single 301 or 302 to HTTPS, not a chain. Then run `curl -I https://yourdomain.com` and confirm it returns 200. If either command shows multiple redirects, the loop is still active.

## Rollback and Recovery

Before changing headers, note the original Advanced configuration. If the site breaks after your edit, restore that block and save. Then test again with curl. If you cannot isolate the cause,

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

[Ask for help](/#consult) with your curl output and NPM Advanced settings.
