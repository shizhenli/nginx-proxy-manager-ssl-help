---
title: "Nginx Proxy Manager 502 After Restart: Check Upstream Host Reachability"
description: "Fix a persistent nginx proxy manager 502 after restart by verifying upstream host reachability from the NPM container, with exact checks and a rollback note."
seo_title: "Nginx Proxy Manager 502 After Restart: Upstream Host Reachability Check"
seo_description: "Fix a persistent nginx proxy manager 502 after restart by verifying upstream host reachability from the NPM container, with exact checks and a rollback note."
keywords:
  - "nginx proxy manager 502"
date: 2026-12-06T11:02:03+08:00
publishDate: 2026-12-06T11:02:03+08:00
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

You restarted Nginx Proxy Manager, and now the proxy host returns 502 even though the upstream service answers on its direct port.

## Confirm the upstream is actually reachable from NPM

A 502 means NPM cannot complete the connection to the upstream. The service may be running, but NPM might be looking at the wrong address or a blocked path. In NPM, open the proxy host and note the exact Forward Hostname/IP and Forward Port. Then enter the NPM container:

`docker exec -it <npm-container> sh`

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

From inside, test the upstream with `nc -zv <host> <port>` or `curl -v http://<host>:<port>`. A successful connection prints "succeeded" or an HTTP response. "Connection refused" means nothing is listening at that address from NPM's network. "Timeout" points to a firewall or network isolation.

## Interpret the result

If the test fails from inside NPM but works from your workstation, the upstream is bound to a different interface or the containers are on separate Docker networks. Use the upstream container's name or service name if both are on the same Docker network, or the host's LAN IP if NPM runs in bridge mode. If the test succeeds, the 502 is likely a protocol mismatch: confirm the upstream expects HTTP, not HTTPS, on that port.

## Verification test

After correcting the hostname or port, save the proxy host and request the URL again. A 200 or the service's normal response confirms the fix. If you still see a **nginx proxy manager 502**, re-run the in-container test before changing anything else.

## Rollback note

If the change makes things worse, restore the previous Forward Hostname/IP and Port, save, and retest the direct port. For guided diagnosis, [ask for help](/#consult).
