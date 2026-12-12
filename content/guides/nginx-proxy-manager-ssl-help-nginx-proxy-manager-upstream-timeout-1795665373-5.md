---
title: "Nginx Proxy Manager Upstream Timeout: Diagnose the Slow but Alive Backend"
description: "Troubleshoot nginx proxy manager upstream timeout when the backend is slow but alive. Check proxy timeouts, verify with curl, and restore the expected outcome."
seo_title: "Nginx Proxy Manager Upstream Timeout: Fix Gateway Timeout When Backend Is Slow"
seo_description: "Troubleshoot nginx proxy manager upstream timeout when the backend is slow but alive. Check proxy timeouts, verify with curl, and restore the expected outcome."
keywords:
  - "nginx proxy manager upstream timeout"
date: 2026-12-12T09:03:09+08:00
publishDate: 2026-12-12T09:03:09+08:00
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

Your Nginx Proxy Manager sits in front of a self-hosted service, and the proxy waits and returns a gateway timeout while the upstream is slow but alive.

## Confirm the upstream is reachable but slow

From the NPM container, run a timed request to the upstream directly, bypassing the proxy:

`docker exec -it <npm-container> curl -o /dev/null -s -w "%{http_code} %{time_total}\n" http://<upstream-ip>:<port>/`

If you see a 200 with a time above 60 seconds, the upstream is alive but exceeds NPM's default proxy timeout. That is your **nginx proxy manager upstream timeout** condition. If the request hangs with no response, the upstream is not just slow—check that the container is running and the port is correct.

## Check the proxy timeout settings

In NPM, open the proxy host and look at the Advanced tab. NPM's default proxy_read_timeout is 60s. If your upstream routinely takes longer, add:

`proxy_read_timeout 300s;`
`proxy_send_timeout 300s;`
`proxy_connect_timeout 60s;`

Save and let NPM reload. Do not set these to unlimited; pick a value slightly above your slowest normal response so a truly dead upstream still fails fast.

## Verify the fix

Repeat the same timed curl through the proxy hostname:

`curl -o /dev/null -s -w "%{http_code} %{time_total}\n" https://<your-domain>/`

A 200 within the new timeout confirms the proxy now waits long enough. A 504 again means the upstream is slower than your new value or is blocking on a dependency—investigate the service itself.

## Rollback note

If the longer timeout causes hung connections or memory pressure, revert the Advanced tab to its previous contents and save. The original 60s behavior returns immediately.

If the timed curl still shows a 504 after raising the timeout, the upstream may be waiting on a database or external call.

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

[Ask for help](/#consult) with the curl timing and your Advanced tab settings.
