---
title: "Nginx Proxy Manager WebSocket 502 After Restart: The Upgrade Header Check"
description: "Proxy host returns 502 after restart even though the upstream service runs on its direct port. Check the WebSocket upgrade headers and verify with a controlled test."
seo_title: "Fix nginx proxy manager websocket 502 After Restart: Upgrade Header Check"
seo_description: "Proxy host returns 502 after restart even though the upstream service runs on its direct port. Check the WebSocket upgrade headers and verify with a controlled test."
keywords:
  - "nginx proxy manager websocket 502"
date: 2026-12-10T11:01:21+08:00
publishDate: 2026-12-10T11:01:21+08:00
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

Your Nginx Proxy Manager proxy host returns 502 after a restart, even though the upstream service answers on its direct port. This points to a WebSocket upgrade handshake that NPM is not forwarding correctly, so the connection fails before the backend can respond.

## Check the proxy host's custom headers

Open the proxy host in NPM and go to the Advanced tab. Look for any custom location block that sets proxy_set_header. The two headers that matter for WebSocket are Upgrade and Connection. They must be present and spelled exactly:

proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "upgrade";

If Upgrade is missing, or Connection is set to close, the backend rejects the upgrade and NPM logs a 502. Add both lines inside the location block, save, and restart the proxy host. This is the most common cause of a **nginx proxy manager websocket 502** after a restart.

## Interpret the result

After saving, open the browser developer tools, go to Network, and reload the page. Find the WebSocket request. A status of 101 Switching Protocols means the upgrade succeeded. A 502 in that column means the headers are still wrong or the upstream port is not the WebSocket port. Check the upstream port in the proxy host against the port your service uses for WebSocket; they are sometimes different from the HTTP port.

## Verification test

From a terminal, run a raw upgrade request against the proxy host:

curl -i -N -H "Connection: Upgrade" -H "Upgrade: websocket" https://your-domain/

A 101 response confirms the fix. A 502 means the backend is not accepting the upgrade, so recheck the headers and port.

## Rollback note

If the 502 persists, remove the two header lines and save to return to the previous state, then confirm the direct port still works before trying again.

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

If you are still stuck, [ask for help](/#consult).
