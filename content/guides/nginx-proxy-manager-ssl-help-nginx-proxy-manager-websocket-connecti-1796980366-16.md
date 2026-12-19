---
title: "WebSocket Connection Failed Through Nginx Proxy Manager: A Focused Fix"
description: "Troubleshoot a WebSocket connection that closes through Nginx Proxy Manager. Check headers, timeouts, and verify with a simple test."
seo_title: "Nginx Proxy Manager WebSocket Connection Failed: Practical Fix"
seo_description: "Troubleshoot a WebSocket connection that closes through Nginx Proxy Manager. Check headers, timeouts, and verify with a simple test."
keywords:
  - "nginx proxy manager websocket connection failed"
date: 2026-12-19T11:02:06+08:00
publishDate: 2026-12-19T11:02:06+08:00
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

You are running a self-hosted app behind Nginx Proxy Manager, and while the page loads, its live WebSocket connection closes through the proxy. This is a common **nginx proxy manager websocket connection failed** symptom, and it usually comes down to missing upgrade headers or a timeout mismatch.

## Check the Upgrade Headers

Open the proxy host in Nginx Proxy Manager and go to the Custom Locations or Advanced tab. WebSocket needs the proxy to pass `Upgrade` and `Connection` headers. If your app uses a path like `/ws`, add a custom location for that path with:

```
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "upgrade";
```

If the headers are absent, the proxy strips the upgrade request and the connection closes immediately. After saving, reload the proxy host.

## Check Timeouts

A WebSocket stays open, so short proxy timeouts can kill it. In the Advanced tab, set `proxy_read_timeout` and `proxy_send_timeout` to at least 3600s. If they are lower, the connection will drop after that interval even when idle.

## Verify the Fix

Open your browser's developer tools, go to the Network tab, filter by WS, and reload the app. A working connection shows status 101 Switching Protocols and stays open. If it still closes, note the close code: 1006 often means the upstream refused the upgrade, so confirm the backend listens on the correct port and path.

## Rollback Note

If the app stops loading after your changes, remove the custom location block and save to restore the previous behavior before retrying with one change at a time.

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

If the connection still fails after these checks, [Ask for help](/#consult) with your proxy host settings and the browser's WebSocket close code.
