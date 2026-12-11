---
title: "Nginx Proxy Manager 502 After Restart: Verify the Upstream Port Before You Rebuild"
description: "After restarting Nginx Proxy Manager, your proxy host returns 502 even though the upstream service runs on its direct port. Follow these checks to confirm the port and restore the proxy."
seo_title: "Nginx Proxy Manager 502 After Restart: Check Upstream Port"
seo_description: "After restarting Nginx Proxy Manager, your proxy host returns 502 even though the upstream service runs on its direct port. Follow these checks to confirm the port and restore the proxy."
keywords:
  - "nginx proxy manager 502 after restart"
date: 2026-12-11T09:02:17+08:00
publishDate: 2026-12-11T09:02:17+08:00
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

You restarted Nginx Proxy Manager, and now the proxy host returns 502 while the upstream service still answers on its direct port. That points to a broken link between the proxy and the upstream, not a dead service.

## Confirm the upstream is reachable from the proxy container

Open a shell in the Nginx Proxy Manager container and test the upstream directly. Use the same hostname or IP and port configured in the proxy host. For example, run `curl -v http://<upstream-host>:<port>` from inside the container. If you get a connection refused or timeout, the proxy cannot reach the upstream even though your browser can from the host. That isolates the problem to networking or port mapping, not the application.

## Check the proxy host's forward port

In the proxy host settings, verify the Forward Hostname / IP and Forward Port match what the upstream actually listens on. A restart can expose a stale port if the service changed its bind address or if a container was recreated with a different internal port. Compare the port in the proxy host with the port you just tested successfully. If they differ, correct the proxy host and save.

## Verification test

After saving, reload the proxy host and request the site again. A 200 or the expected application response confirms the fix. If the 502 persists, repeat the in-container curl to confirm the upstream is still reachable from the proxy's network.

## Rollback note

If you changed the forward port and the 502 remains, revert to the previous port value and re-test the direct upstream port before making further changes. This keeps the diagnosis controlled.

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

For a guided review of your **nginx proxy manager 502 after restart**, [ask for help](/#consult).
