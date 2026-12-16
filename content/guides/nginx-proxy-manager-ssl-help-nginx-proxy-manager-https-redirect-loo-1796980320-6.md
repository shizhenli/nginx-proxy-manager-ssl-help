---
title: "Nginx Proxy Manager HTTPS Redirect Loop: Fix the Scheme Mismatch on Your Backend"
description: "Stuck in an Nginx Proxy Manager HTTPS redirect loop? Learn how to check the backend scheme setting and break the cycle with one test."
seo_title: "Nginx Proxy Manager HTTPS Redirect Loop: Fix Backend Scheme Mismatch"
seo_description: "Stuck in an Nginx Proxy Manager HTTPS redirect loop? Learn how to check the backend scheme setting and break the cycle with one test."
keywords:
  - "nginx proxy manager https redirect loop"
date: 2026-12-16T09:02:17+08:00
publishDate: 2026-12-16T09:02:17+08:00
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

You are running Nginx Proxy Manager in front of a self-hosted service, and your browser keeps bouncing between HTTP and HTTPS until it gives up with a too-many-redirects error. This is a classic **nginx proxy manager https redirect loop**, and it usually comes down to one setting: the scheme NPM uses to talk to your backend.

## Check the Scheme in Your Proxy Host

Open the proxy host in NPM and look at the Details tab. Find the Scheme dropdown. If your backend service itself forces HTTPS (for example, it redirects all HTTP requests to HTTPS), but NPM is set to http, the backend sends a redirect back to NPM, which sends it back to the backend, and the loop begins.

Set the Scheme to https if your backend listens on HTTPS. If your backend only speaks HTTP, leave it as http and instead check whether the backend has its own forced HTTPS redirect enabled. Disable that redirect on the backend so NPM handles TLS termination.

## Interpret the Result

After saving, clear your browser cache or use a private window. If the page loads normally, the mismatch was the cause. If the loop persists, the backend may be sending a redirect based on the X-Forwarded-Proto header. In that case, ensure NPM is forwarding the correct scheme and that your backend trusts the proxy headers.

## Verification Test

Run a quick curl from a terminal: curl -I https://your-domain.com. A single 200 or 302 response is healthy. Repeated 301 or 302 responses pointing back to the same host indicate the loop is still active.

## Rollback Note

If changes make the service unreachable, revert the Scheme setting to its original value and save. You can then diagnose the backend redirect rule in isolation before reconnecting it to NPM.

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

If you have confirmed the scheme and the loop remains, [Ask for help](/#consult) with your proxy host configuration and backend response headers.
