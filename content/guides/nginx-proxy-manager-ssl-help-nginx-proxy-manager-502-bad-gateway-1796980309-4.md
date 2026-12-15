---
title: "Nginx Proxy Manager 502 After Restart: Check the Upstream Host Binding"
description: "Proxy host returns 502 after restart even though the upstream service runs on its direct port. Check the upstream host binding and restore the proxy."
seo_title: "Nginx Proxy Manager 502 Bad Gateway After Restart: Fix Upstream Host Binding"
seo_description: "Proxy host returns 502 after restart even though the upstream service runs on its direct port. Check the upstream host binding and restore the proxy."
keywords:
  - "nginx proxy manager 502 bad gateway"
date: 2026-12-15T11:02:03+08:00
publishDate: 2026-12-15T11:02:03+08:00
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

You restarted Nginx Proxy Manager and now the proxy host returns 502, even though the upstream service still answers on its direct port. This is a common **nginx proxy manager 502 bad gateway** symptom after a restart, and it usually points to the upstream host binding rather than the service itself.

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

## Check the upstream host value

Open the proxy host in Nginx Proxy Manager and look at the Forward Hostname / IP field. If it contains localhost or 127.0.0.1, the proxy container is trying to reach the service inside its own network namespace, not on the Docker host. That fails after a restart because the proxy container no longer shares the host loopback.

## Interpret the result

If the field shows localhost or 127.0.0.1, replace it with the Docker host's LAN IP or the upstream container name on the same Docker network. Save the host. If the field already shows a reachable IP or container name, this is not the cause and you should stop here rather than changing more settings.

## Verification test

From the Nginx Proxy Manager container, run a quick request to the upstream on its direct port, for example curl -I http://<upstream-ip>:<port>. A 200 or 3xx response means the proxy can reach the service. Then reload the proxy host URL in the browser; it should return the expected page instead of 502.

## Rollback note

If the change does not fix the 502, restore the original Forward Hostname / IP value and save the host again before trying another diagnosis. If you need a second pair of eyes, [Ask for help](/#consult).
