---
title: "Nginx Proxy Manager 502 After Restart: Diagnose the Upstream Before Changing Config"
description: "Fix a 502 after restarting Nginx Proxy Manager by checking the upstream container's network and port binding, then verifying with curl."
seo_title: "Nginx Proxy Manager 502 After Restart: Upstream Diagnosis"
seo_description: "Fix a 502 after restarting Nginx Proxy Manager by checking the upstream container's network and port binding, then verifying with curl."
keywords:
  - "nginx proxy manager 502"
date: 2026-12-15T09:02:15+08:00
publishDate: 2026-12-15T09:02:15+08:00
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

## Start with the upstream, not the proxy

You restarted Nginx Proxy Manager, and now the proxy host returns 502 even though the upstream service still answers on its direct port. That points to the proxy losing its route to the upstream, not a dead service. This is a common **nginx proxy manager 502** pattern after a restart.

## Check the upstream container network

Open your Docker host and run `docker ps` to confirm the upstream container is up. Then run `docker inspect <upstream-container> --format '{{json .NetworkSettings.Networks}}'`. Look for the network name NPM uses. If the upstream is on a different network than NPM, the proxy cannot resolve it. Result interpretation: same network name means routing is likely fine; different names mean you must attach the upstream to NPM's network or use the host IP.

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

Next, check the port binding with `docker port <upstream-container>`. If the container listens on 8080 but the proxy host forwards to 80, the 502 is expected. Correct the forward port in the proxy host and save.

## Verification test

From inside the NPM container, run `docker exec -it <npm-container> curl -I http://<upstream-name>:<port>`. A 200 or 3xx response means the proxy can reach the upstream. A connection refused or timeout means the network or port is still wrong. Then reload the proxy host in the browser and confirm the expected page appears.

## Rollback and recovery

If a network or port change makes things worse, revert the proxy host forward port to its previous value and restart only the upstream container, not NPM. Keep a note of the working network name before editing. If the checks stay ambiguous, [Ask for help](/#consult) with the inspect output and the exact curl result.
