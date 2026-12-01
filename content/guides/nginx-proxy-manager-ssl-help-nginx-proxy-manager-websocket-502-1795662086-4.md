---
title: "Nginx Proxy Manager WebSocket 502: Fix the Upgrade Header Mismatch"
description: "Proxy host returns 502 after restart even though the upstream service runs on its direct port. Check the WebSocket upgrade headers in NPM and verify with a simple test."
seo_title: "Nginx Proxy Manager WebSocket 502: Fix the Upgrade Header"
seo_description: "Proxy host returns 502 after restart even though the upstream service runs on its direct port. Check the WebSocket upgrade headers in NPM and verify with a simple test."
keywords:
  - "nginx proxy manager websocket 502"
date: 2026-12-01T09:02:09+08:00
publishDate: 2026-12-01T09:02:09+08:00
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

You restarted the proxy host and now it returns 502 even though your self-hosted service still answers on its direct port.

## Confirm the upstream is actually reachable

From the NPM container, run `curl -i http://<upstream-ip>:<port>` (or `https://` if TLS is used). A 200 or 101 response means the service is up. A connection refused or timeout means the problem is upstream, not NPM. If the direct port works from your browser but not from inside the NPM container, check Docker networks and firewall rules between containers.

## Check the WebSocket upgrade headers

In the proxy host, open the Custom Locations or Advanced tab and confirm these headers are present:

```
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "upgrade";
```

If they are missing, NPM forwards the request without the upgrade handshake. The upstream may reject it or close the connection, and NPM reports 502. Add them, save, and restart the proxy host. This is the most common cause of an **nginx proxy manager websocket 502** after a restart.

## Verify with a handshake test

Run `curl -i -H "Connection: Upgrade" -H "Upgrade: websocket" http://<your-domain>/<path>`. A 101 Switching Protocols response means the proxy now passes the upgrade. A 502 means the upstream still refuses the handshake; check the service's own WebSocket listener and path.

## Rollback note

If the 502 persists, remove the two header lines you added, save, and restart. Then compare the working direct-port response with the proxied response to isolate whether the fault is in NPM or the service. For a guided diagnosis,

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

[Ask for help](/#consult).
