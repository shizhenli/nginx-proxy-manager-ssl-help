---
title: "Nginx Proxy Manager WebSocket Connection Failed: Fix the Upgrade Header"
description: "WebSocket connections close through Nginx Proxy Manager when the Upgrade and Connection headers are not forwarded. Learn the exact proxy settings to check, how to interpret them, and how to verify the fix."
seo_title: "Nginx Proxy Manager WebSocket Connection Failed: Fix the Upgrade Header"
seo_description: "WebSocket connections close through Nginx Proxy Manager when the Upgrade and Connection headers are not forwarded. Learn the exact proxy settings to check, how to interpret them, and how to verify the fix."
keywords:
  - "nginx proxy manager websocket connection failed"
date: 2026-12-13T11:02:03+08:00
publishDate: 2026-12-13T11:02:03+08:00
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

You have Nginx Proxy Manager in front of a self-hosted app, the page loads, but its live WebSocket connection keeps closing through the proxy.

## Check the proxy host's custom headers

Open the proxy host in Nginx Proxy Manager and go to the Advanced tab. WebSocket traffic needs two headers forwarded to the upstream: Upgrade and Connection. Add these under Custom Nginx Configuration if they are missing:

```
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "upgrade";
```

Save and wait for the change to apply. If the headers are already present, compare them character by character with the lines above; a misspelled variable or a quoted Upgrade value will silently break the handshake.

## Interpret the result

Reload the app and watch the browser's developer tools Network tab. A working handshake shows a 101 Switching Protocols response on the WebSocket request. If you still see 200, 400, or a closed socket, the upgrade headers are not reaching the upstream, or the upstream service itself is not listening for WebSocket on that port. Confirm the upstream port in the proxy host matches the port your service actually uses.

## Verification test

From a terminal, run a WebSocket handshake against your public hostname and look for the 101 status line. Then interact with the app for a minute; the live connection should stay open instead of dropping.

## Rollback note

If the app stops loading after your header edit, remove the added lines, save, and reload. That restores the previous behavior while you recheck the syntax. If the handshake still fails after these checks, this **nginx proxy manager websocket connection failed** case usually needs a closer look at the upstream service and its logs;

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

[Ask for help](/#consult) with the handshake response and the proxy host's Advanced tab contents.
