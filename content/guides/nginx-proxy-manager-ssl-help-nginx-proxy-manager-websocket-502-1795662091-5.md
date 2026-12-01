---
title: "Nginx Proxy Manager WebSocket 502: Diagnose the Upgrade Handshake"
description: "A practical troubleshooting guide for when your app loads but its live WebSocket connection closes with a 502 through Nginx Proxy Manager. Learn exact checks, result interpretation, and a verification test."
seo_title: "Nginx Proxy Manager WebSocket 502: Fix the Upgrade Handshake"
seo_description: "A practical troubleshooting guide for when your app loads but its live WebSocket connection closes with a 502 through Nginx Proxy Manager. Learn exact checks, result interpretation, and a verification test."
keywords:
  - "nginx proxy manager websocket 502"
date: 2026-12-01T11:02:04+08:00
publishDate: 2026-12-01T11:02:04+08:00
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

Your app loads fine through Nginx Proxy Manager, but its live WebSocket connection keeps closing with a 502 error.

## Confirm the failure point

Open your browser's developer tools, go to the Network tab, and filter for WS. Reload the app. If the WebSocket request shows a 502 status and the handshake never completes, the proxy is rejecting the upgrade before it reaches your backend. This is the classic **nginx proxy manager websocket 502** symptom. If you see a 101 Switching Protocols followed by a close, the problem is upstream, not in the proxy.

## Check the proxy host's custom configuration

In Nginx Proxy Manager, edit the proxy host and open the Advanced tab. Look for the Custom Nginx Configuration box. WebSocket upgrades require explicit headers. Add or confirm these lines:

proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "upgrade";
proxy_http_version 1.1;

If the Connection header is set to "close" or missing, the upgrade fails. After saving, the proxy reloads automatically. If the 502 persists, check the upstream service is listening on the correct port and that its own WebSocket endpoint is reachable directly (bypassing the proxy) using a tool like websocat or a browser test page. A direct connection that also fails means the backend is the issue, not NPM.

## Verification test

Reload the app and watch the Network tab again. A successful fix shows a 101 Switching Protocols response, and the WS connection stays open. If you still see 502, revert your custom configuration to the previous state and save, then confirm the app loads as before. This rollback prevents leaving the proxy in a broken state while you investigate further.

If the handshake still fails after these checks,

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

[Ask for help](/#consult) with your proxy host settings and the exact WebSocket request details.
