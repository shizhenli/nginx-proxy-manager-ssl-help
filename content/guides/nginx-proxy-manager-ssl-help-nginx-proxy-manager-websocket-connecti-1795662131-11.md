---
title: "WebSocket Connection Closes Through Nginx Proxy Manager: Diagnose the Upgrade Handshake"
description: "Troubleshoot a WebSocket connection that closes through Nginx Proxy Manager by checking the Upgrade and Connection headers, then verify with a handshake test."
seo_title: "Nginx Proxy Manager WebSocket Connection Failed: Fix the Upgrade Handshake"
seo_description: "Troubleshoot a WebSocket connection that closes through Nginx Proxy Manager by checking the Upgrade and Connection headers, then verify with a handshake test."
keywords:
  - "nginx proxy manager websocket connection failed"
date: 2026-12-04T11:02:02+08:00
publishDate: 2026-12-04T11:02:02+08:00
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

You're running a self-hosted app behind Nginx Proxy Manager, the page loads, but its live WebSocket connection closes through the proxy.

## Check the WebSocket upgrade headers

Open the proxy host in Nginx Proxy Manager and go to the Custom Locations or Advanced tab. Confirm the location forwards these headers to the upstream:

```
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "upgrade";
```

If either line is missing, the proxy strips the upgrade request and the connection closes. Add both, save, and wait for NPM to reload.

## Interpret the result

After saving, reload the app. If the live connection stays open, the handshake now passes. If it still closes, check the upstream service's own WebSocket path and port; a wrong path or port will also drop the upgrade. Use your browser's developer tools, Network tab, filter WS: a 101 Switching Protocols means success, while a 200 or 400 means the upgrade never reached the backend.

## Verification test

From a terminal, run:

```
curl -i -N -H "Connection: Upgrade" -H "Upgrade: websocket" -H "Sec-WebSocket-Version: 13" -H "Sec-WebSocket-Key: test" https://your-domain.example/socket
```

A 101 response confirms the proxy forwards the upgrade. A 200 or 400 means the headers are still not applied.

## Rollback note

If the app breaks after adding the headers, remove the two proxy_set_header lines and save to restore the previous behavior. This isolates whether the change caused the issue.

If the handshake still fails after these checks, the **nginx proxy manager websocket connection failed** error may involve a conflicting config or upstream timeout.

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

[Ask for help](/#consult) with your proxy host settings and the curl output.
