---
title: "Nginx Proxy Manager WebSocket 502: Check the Upgrade Headers"
description: "Proxy host returns 502 after restart even though the upstream service runs on its direct port. Check WebSocket upgrade headers in Nginx Proxy Manager to restore the expected outcome."
seo_title: "Nginx Proxy Manager WebSocket 502: Fix Missing Upgrade Headers"
seo_description: "Proxy host returns 502 after restart even though the upstream service runs on its direct port. Check WebSocket upgrade headers in Nginx Proxy Manager to restore the expected outcome."
keywords:
  - "nginx proxy manager websocket 502"
date: 2026-12-17T09:02:19+08:00
publishDate: 2026-12-17T09:02:19+08:00
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

You restarted the proxy host and now get a 502 in the browser even though the self-hosted service answers on its direct port.

## Confirm the failure is WebSocket-specific

Open the browser developer tools, go to the Network tab, and reload the failing page. Look for a request with status 101 (Switching Protocols) or a WebSocket connection attempt. If that request returns 502 while normal HTTP requests succeed, the proxy is rejecting the upgrade handshake. This is the classic **nginx proxy manager websocket 502** pattern.

## Check the upgrade headers

In Nginx Proxy Manager, edit the proxy host and open the Advanced tab. The location block must forward the upgrade and connection headers. Add or confirm these lines inside the location block:

proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "upgrade";

If the upstream service expects a specific host header, also set proxy_set_header Host $host;. Save the proxy host and wait for NPM to reload.

## Verification test

Reload the page and watch the Network tab again. The WebSocket request should now return 101 Switching Protocols, and the page should load without a 502. If it still fails, temporarily remove the custom header lines, save, and retest to confirm whether the headers caused the change.

## Rollback note

If the 502 persists or new errors appear, revert the Advanced tab to its previous content and save. Then compare the upstream port and container network before making further changes.

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

For a guided review of your proxy host configuration, [Ask for help](/#consult).
