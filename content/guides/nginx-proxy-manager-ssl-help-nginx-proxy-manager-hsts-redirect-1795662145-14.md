---
title: "Nginx Proxy Manager HSTS Redirect: Break the HTTP/HTTPS Loop"
description: "Stuck in an HTTP to HTTPS redirect loop with Nginx Proxy Manager? Learn how to isolate HSTS and redirect conflicts, verify the fix, and recover safely."
seo_title: "Fix nginx proxy manager hsts redirect loop: practical steps"
seo_description: "Stuck in an HTTP to HTTPS redirect loop with Nginx Proxy Manager? Learn how to isolate HSTS and redirect conflicts, verify the fix, and recover safely."
keywords:
  - "nginx proxy manager hsts redirect"
date: 2026-12-06T09:02:15+08:00
publishDate: 2026-12-06T09:02:15+08:00
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

You are running Nginx Proxy Manager in front of a self-hosted service, and your browser keeps bouncing between HTTP and HTTPS until it stops with a too many redirects error.

## Check the redirect source first

Open the proxy host in NPM and look at the SSL tab. Confirm whether Force SSL, HSTS Enabled, and HSTS Subdomains are on. Then check the Advanced tab for any custom redirect directives. A common cause is a second redirect added in Advanced while Force SSL already handles the scheme change. Remove duplicate redirects and save. If the loop persists, temporarily disable HSTS Enabled to rule out cached HSTS rules in the browser.

## Interpret the result correctly

If the loop stops after removing the duplicate redirect, the conflict was between NPM's built-in Force SSL and your custom rule. If it continues, clear the browser's HSTS cache for the domain and retest. A persistent loop with HSTS off points to an upstream service that itself redirects to HTTPS, creating a back-and-forth with NPM.

## Verify with a single request

Use curl to request the HTTP URL without following redirects: curl -I http://yourdomain.com. You should see one 301 or 302 to https, not a chain. Then request the HTTPS URL and confirm a 200 response. This isolates whether the loop is at the proxy or the backend.

## Roll back if needed

If changes make the site unreachable, re-enable the previous SSL settings in NPM and save. Restart the NPM container only if the UI becomes unresponsive. Keep a note of the original Advanced configuration so you can restore it exactly.

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

For a controlled diagnosis of your **nginx proxy manager hsts redirect** setup, [ask for help](/#consult).
