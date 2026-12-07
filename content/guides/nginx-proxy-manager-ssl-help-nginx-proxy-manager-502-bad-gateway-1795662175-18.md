---
title: "Nginx Proxy Manager 502 After Restart: When the Upstream Port Is Right but the Proxy Still Fails"
description: "Proxy host returns 502 after restart even though the upstream service runs on its direct port. Check the upstream port in NPM, verify with curl, and recover safely."
seo_title: "Nginx Proxy Manager 502 Bad Gateway After Restart: Fix the Upstream Port"
seo_description: "Proxy host returns 502 after restart even though the upstream service runs on its direct port. Check the upstream port in NPM, verify with curl, and recover safely."
keywords:
  - "nginx proxy manager 502 bad gateway"
date: 2026-12-07T09:02:17+08:00
publishDate: 2026-12-07T09:02:17+08:00
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

You restarted your stack, and now the proxy host returns 502 even though the upstream service still answers on its direct port.

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

## Confirm the upstream is truly reachable
From the NPM container or host, run:
`curl -I http://<upstream-ip>:<port>`
A 200 or 3xx means the service is alive. A connection refused or timeout means the problem is upstream, not NPM. If it works, move on.

## Check the port NPM is actually using
Open the proxy host and compare the Forward Hostname / IP and Forward Port with the port that answered your curl test. A common post-restart failure is a stale port: the service moved to a new container IP or port, but NPM still points at the old one. Update the port, save, and wait for the change to apply.

## Verify the proxy path
Test through NPM, not just directly:
`curl -I https://your.domain`
If you get 502 here but the direct test passed, the mismatch is in NPM's upstream settings. If it returns 200, the fix worked.

## Rollback note
If editing the port makes things worse, revert to the previous Forward Hostname / IP and Port, save, and retest the direct curl. Keep the working config until you confirm the new one.

This is the classic **nginx proxy manager 502 bad gateway** pattern after a restart: the service is up, but the proxy is dialing the wrong address. If the port matches and curl still fails through NPM, [ask for help](/#consult) before changing more settings.
