---
title: "Nginx Proxy Manager 502 After Restart: Verify the Upstream Port Binding"
description: "Troubleshoot a 502 error after restarting Nginx Proxy Manager by checking whether the upstream service is bound to the correct port and interface."
seo_title: "Nginx Proxy Manager 502 After Restart: Fix Upstream Port Binding"
seo_description: "Troubleshoot a 502 error after restarting Nginx Proxy Manager by checking whether the upstream service is bound to the correct port and interface."
keywords:
  - "nginx proxy manager 502 after restart"
date: 2026-12-18T09:02:16+08:00
publishDate: 2026-12-18T09:02:16+08:00
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

You restarted Nginx Proxy Manager, and now the proxy host returns 502 even though your upstream service is still running on its direct port.

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

## Check the upstream port binding

On the Docker host, run `docker ps --format 'table {{.Names}}\t{{.Ports}}'` and locate your upstream container. Look for a mapping like `0.0.0.0:8080->80/tcp` or `[::]:8080->80/tcp`. If the host side is empty or shows only `127.0.0.1:8080->80/tcp`, NPM cannot reach it from its own container network. That mismatch is a common cause of a **nginx proxy manager 502 after restart**.

## Confirm NPM can resolve and reach the upstream

Enter the NPM container with `docker exec -it nginx-proxy-manager sh`. Then run `getent hosts <upstream-name>` using the container name or service name from your proxy host settings. A returned IP means DNS is fine. Next, test the port directly: `nc -zv <upstream-name> <port>`. If it reports refused or times out, the upstream is not listening on that port inside the Docker network. If it succeeds, the issue is in the proxy host configuration, not connectivity.

## Verification test

From the NPM container, run `curl -I http://<upstream-name>:<port>`. A 200 or 3xx response confirms the upstream is reachable. Then reload the proxy host in the browser. If it still returns 502, compare the forward hostname and port in NPM with the values you just tested.

## Rollback and recovery

If you changed the upstream port mapping, revert it and restart the upstream container. Then restart NPM and retest. If the problem persists, [Ask for help](/#consult) with the output of the commands above.
