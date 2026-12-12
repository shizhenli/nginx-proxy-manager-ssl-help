---
title: "Nginx Proxy Manager Redirect Loop HTTPS: Diagnose the HTTP-to-HTTPS Cycle Before Changing Settings"
description: "Browser stuck in an HTTP-to-HTTPS redirect loop with Nginx Proxy Manager? Follow these checks to find the cause and restore normal HTTPS redirection."
seo_title: "Nginx Proxy Manager Redirect Loop HTTPS: Stop the HTTP/HTTPS Bounce"
seo_description: "Browser stuck in an HTTP-to-HTTPS redirect loop with Nginx Proxy Manager? Follow these checks to find the cause and restore normal HTTPS redirection."
keywords:
  - "nginx proxy manager redirect loop https"
date: 2026-12-12T11:02:48+08:00
publishDate: 2026-12-12T11:02:48+08:00
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

You are running Nginx Proxy Manager in front of a self-hosted service, and when you enable the HTTPS redirect, the browser bounces between HTTP and HTTPS until it reports too many redirects.

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

## Check the Proxy Host Scheme and Redirect Setting

Open the proxy host in NPM. Confirm the scheme is set to http and the forward port matches your service. Then look at the SSL tab: if Force SSL is enabled, the redirect should go from HTTP to HTTPS once. If your upstream service also forces HTTPS, the loop begins. Temporarily disable Force SSL in NPM and test the site over HTTP. If it loads, the upstream is likely issuing its own redirect.

## Inspect the Upstream Service Redirect

Check your self-hosted application's configuration for a base URL or HTTPS enforcement. Many apps redirect to HTTPS when they detect a forwarded header. Set the app's trusted proxy or forwarded header option so it respects NPM's scheme. If the app has its own redirect, disable it and let NPM handle the HTTPS redirect.

## Verification Test

Clear the browser cache or use a private window. Request the HTTP URL and watch the network tab: you should see one 301 or 308 to HTTPS, then a 200 response. If you see repeated 301s between the same two URLs, the loop is still active.

## Rollback and Recovery

If changes make the site unreachable, re-enable Force SSL in NPM and revert the upstream redirect setting. Restore the last working proxy host configuration from a backup if needed. This **nginx proxy manager redirect loop https** diagnosis should be done one change at a time so you can roll back cleanly. For guided help, [ask for help](/#consult).
