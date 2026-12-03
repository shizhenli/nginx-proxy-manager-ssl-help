---
title: "Nginx Proxy Manager 502 After Restart: When the Upstream Container Network Is the Culprit"
description: "Proxy host returns 502 after restart even though the upstream service runs on its direct port. Check the Docker network and restore the expected outcome with a controlled diagnosis."
seo_title: "Nginx Proxy Manager 502 After Restart: When the Upstream Container Network Is the Culprit"
seo_description: "Proxy host returns 502 after restart even though the upstream service runs on its direct port. Check the Docker network and restore the expected outcome with a controlled diagnosis."
keywords:
  - "nginx proxy manager 502 after restart"
date: 2026-12-02T09:02:10+08:00
publishDate: 2026-12-02T09:02:10+08:00
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

You restarted Nginx Proxy Manager, and now the proxy host returns 502 although the upstream service is running on its direct port. This points to a broken network path between the NPM container and the upstream container, not a dead service.

## Check the Upstream Container Network

First, confirm the upstream container is on the same Docker network as Nginx Proxy Manager. Run `docker network inspect <network_name>` and look for both containers. If the upstream is missing, NPM cannot resolve its hostname. Next, from inside the NPM container, run `docker exec -it <npm_container> ping <upstream_hostname>`. A successful ping means DNS resolution works. If it fails, the network attachment is the problem. Also verify the upstream port: `docker exec -it <npm_container> curl -v http://<upstream_hostname>:<port>`. A connection refused or timeout confirms the network or port mismatch.

## Interpret the Results

If ping succeeds but curl fails, the upstream service may be bound only to localhost inside its container. Check its configuration to listen on 0.0.0.0. If both fail, reattach the upstream container to the NPM network with `docker network connect <network_name> <upstream_container>`. After any change, restart the upstream container, not NPM.

## Verification Test

From the NPM container, run the curl command again. A 200 or 302 response means the path is restored. Then open the proxy host URL in a browser and confirm it loads without a 502. If it still fails, check NPM logs for upstream timeout errors.

## Rollback and Recovery

If reattaching the network causes issues, disconnect the upstream container with `docker network disconnect <network_name> <upstream_container>` and restore its previous network settings. This **nginx proxy manager 502 after restart** issue is often resolved by ensuring both containers share a network. For guided diagnosis, [ask for help](/#consult).

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")
