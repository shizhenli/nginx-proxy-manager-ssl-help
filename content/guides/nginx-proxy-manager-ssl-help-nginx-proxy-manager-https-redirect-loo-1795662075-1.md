---
title: "Nginx Proxy Manager HTTPS Redirect Loop: Check the Upstream Scheme First"
description: "Stop the browser bouncing between HTTP and HTTPS in Nginx Proxy Manager by checking the upstream scheme and forcing HTTPS in one place."
seo_title: "Fix Nginx Proxy Manager HTTPS Redirect Loop"
seo_description: "Stop the browser bouncing between HTTP and HTTPS in Nginx Proxy Manager by checking the upstream scheme and forcing HTTPS in one place."
keywords:
  - "nginx proxy manager https redirect loop"
date: 2026-11-29T11:01:45+08:00
publishDate: 2026-11-29T11:01:45+08:00
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

Your browser keeps flipping between HTTP and HTTPS on a self-hosted app behind Nginx Proxy Manager until it gives up with too many redirects.

## Confirm where the loop starts

Open the proxy host in NPM and check the scheme and port under the Forward Hostname / IP fields. If the upstream service is plain HTTP but NPM forwards to HTTPS, or the app itself forces HTTPS while NPM also forces it, each side keeps redirecting the other. The exact result to look for: the browser address bar alternates between http:// and https:// for the same host, and the network tab shows repeated 301 or 302 responses.

## Check the redirect settings

In the proxy host's Advanced tab, look for a custom location or configuration that adds a redirect to HTTPS. If the SSL tab already has Force SSL enabled, remove the duplicate redirect. Then confirm the upstream app's own HTTPS setting is off, or that it trusts the X-Forwarded-Proto header NPM sends. A single redirect owner is the goal.

## Verification test

Save the host and open a private window. Request the HTTP URL once and watch the redirect chain in the browser's network panel. You should see exactly one redirect to HTTPS, then a 200 response. If the chain still repeats, disable Force SSL temporarily and retest to isolate which layer is redirecting.

## Rollback note

Before changing advanced configuration, copy the existing block somewhere safe. If the site breaks, paste it back and save; NPM reloads the host immediately. For persistent **nginx proxy manager https redirect loop** cases,

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

[Ask for help](/#consult) with the redirect chain and your proxy host settings.
