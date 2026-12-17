---
title: "WebSocket Closes Through Nginx Proxy Manager: Diagnose the 502"
description: "Your app loads but its live WebSocket connection closes through Nginx Proxy Manager. Follow these checks to diagnose and fix the nginx proxy manager websocket 502 error."
seo_title: "Nginx Proxy Manager WebSocket 502: Fix Dropped Connections"
seo_description: "Your app loads but its live WebSocket connection closes through Nginx Proxy Manager. Follow these checks to diagnose and fix the nginx proxy manager websocket 502 error."
keywords:
  - "nginx proxy manager websocket 502"
date: 2026-12-17T11:02:05+08:00
publishDate: 2026-12-17T11:02:05+08:00
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

Your app loads fine, but its live WebSocket connection keeps closing through Nginx Proxy Manager, and you want to restore a stable connection.

## Confirm the WebSocket Upgrade Reaches the Proxy

Open your browser's developer tools, go to the Network tab, and filter for WS. Reload the app and click the failing WebSocket request. Under Headers, check the request includes `Upgrade: websocket` and `Connection: Upgrade`. If those headers are missing, the client is not attempting a proper upgrade, and the proxy is not the cause. If they are present, look at the response status: a 502 here means the proxy accepted the upgrade but the upstream closed or refused it.

## Check the Upstream Service and Port

In Nginx Proxy Manager, open the host's Proxy Host settings and confirm the Forward Hostname/IP and Forward Port match the service's actual WebSocket listener. Many apps expose WebSockets on the same port as HTTP, but some use a separate port. From the NPM container, run `curl -i http://<upstream>:<port>` and look for a valid HTTP response. A connection refused or timeout means the upstream is not reachable, which produces the **nginx proxy manager websocket 502** you are seeing.

## Verify the Fix

After correcting the upstream address or starting the service, return to the browser, clear the Network tab, and reload. The WebSocket request should now show status 101 Switching Protocols and remain open. Watch for at least one minute to confirm it does not close.

## Rollback Note

If you changed the proxy host configuration and the connection worsens, revert to the previous Forward Hostname/IP and Port values before making further changes. Keep a note of the original settings so you can restore them quickly.

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

If the upstream responds correctly but the WebSocket still drops, [Ask for help](/#consult) with the request headers and upstream response details.
