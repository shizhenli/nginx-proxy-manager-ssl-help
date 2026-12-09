---
title: "Nginx Proxy Manager HTTPS Redirect Loop: Stop the HTTP/HTTPS Ping-Pong"
description: "Troubleshoot an nginx proxy manager https redirect loop where the browser bounces between HTTP and HTTPS. Learn specific checks, interpretation, and a verification test to break the cycle."
seo_title: "Nginx Proxy Manager HTTPS Redirect Loop: Stop the HTTP/HTTPS Ping-Pong"
seo_description: "Troubleshoot an nginx proxy manager https redirect loop where the browser bounces between HTTP and HTTPS. Learn specific checks, interpretation, and a verification test to break the cycle."
keywords:
  - "nginx proxy manager https redirect loop"
date: 2026-12-09T09:02:12+08:00
publishDate: 2026-12-09T09:02:12+08:00
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

You are running Nginx Proxy Manager in front of a self-hosted service, and your browser keeps bouncing between HTTP and HTTPS until it reports too many redirects.

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

## Check the Redirect Configuration

Open the proxy host in NPM and go to the SSL tab. Confirm that Force SSL is enabled and that HTTP/2 Support is set as intended. If Force SSL is on, NPM should redirect HTTP to HTTPS once. A loop usually means something else is also redirecting. Check your upstream service's configuration for its own HTTPS redirect or base URL setting. If the service forces HTTPS internally while NPM also forces it, the two can fight. Temporarily disable Force SSL in NPM and test direct HTTP access to the service. If the loop stops, the upstream is likely the second redirect source.

## Interpret the Result

If disabling Force SSL stops the loop, re-enable it and remove the upstream redirect instead. If the loop persists even with Force SSL off, inspect the service's environment variables or config files for a redirect to HTTPS. Look for headers like X-Forwarded-Proto being mishandled. The service may see HTTP from NPM and redirect to HTTPS, which NPM then forwards as HTTP again. Set the service to trust the proxy and use the forwarded protocol.

## Verification Test

After adjusting, clear your browser cache or use a private window. Request the HTTP URL and confirm it redirects once to HTTPS and loads the service. Then request the HTTPS URL directly and confirm no further redirect occurs. Use curl -I http://yourdomain to see the status code chain; a single 301 or 308 to HTTPS is correct.

## Rollback Note

If changes break access, revert the last NPM setting or upstream config change and restart the service. Keep a note of the original values. For deeper diagnosis of an **nginx proxy manager https redirect loop**, [ask for help](/#consult) before making further changes.
