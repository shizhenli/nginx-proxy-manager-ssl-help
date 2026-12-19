---
title: "Nginx Proxy Manager 502 After Restart: Verify the Upstream Resolves"
description: "Trace why a 502 appears only after restart: confirm the upstream resolves inside the container, then repair DNS, ports, or proxy host config."
seo_title: "Nginx Proxy Manager 502 After Restart: Resolve the Upstream Host"
seo_description: "Trace why a 502 appears only after restart: confirm the upstream resolves inside the container, then repair DNS, ports, or proxy host config."
keywords:
  - "nginx proxy manager 502 after restart"
date: "2026-11-15T18:43:25+08:00"
publishDate: "2026-11-15T18:43:25+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

A 502 immediately after a restart usually means the proxy host is fine but the upstream name no longer resolves to a reachable address from inside the Nginx Proxy Manager container. Restart order, container DNS, and a backend that has not yet bound its port are the three usual suspects. This guide walks through confirming **nginx proxy manager 502 after restart** against the actual resolution path, then repairing it without breaking working hosts.

## Quick triage: match the signal to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| 502 only after a host reboot, works after a manual restart of the stack | Backend container started after NPM, or DNS not ready at boot | `docker compose ps` and the backend's own logs |
| 502 with `host not found in upstream` in the error log | Upstream hostname does not resolve inside the NPM container | `docker exec` a DNS lookup for the upstream name |
| 502 with `connect() failed (111: Connection refused)` | Name resolves, but nothing is listening on that port | `ss -lntp` on the backend host, or the container's published ports |
| 502 with `no live upstreams` or repeated timeouts | Backend is up but slow, or bound to 127.0.0.1 only | Backend bind address and response time from the NPM container |
| 502 on one host only, others fine | Per-host config error: wrong port, wrong scheme, or stale custom location | The proxy host's Forward Hostname / Forward Port fields |
| 502 plus certificate warnings in the browser | TLS terminated at the wrong layer or upstream scheme mismatch | Whether the backend expects HTTP or HTTPS |

## Where the 502 is actually generated

Nginx Proxy Manager runs Nginx inside a container. Every proxy host becomes a server block under `/data/nginx/proxy_host/` inside that container, which maps to the `data` volume on the host (commonly `./data/nginx/proxy_host/` next to your `docker-compose.yml`). When a request arrives, Nginx resolves the `proxy_pass` hostname at startup and again on reload. If the name cannot be resolved, Nginx refuses to load the config or logs `host not found in upstream`. If it resolves but the connection is refused, you get a 502 with a `connect() failed` line.

That distinction matters: a resolution failure and a connection failure look identical in the browser but need different fixes. Start by reading the error log rather than changing settings.

```bash
# Find the container name first
docker ps --format '{{.Names}}\t{{.Image}}'

# Tail the Nginx error log from inside the container
docker exec -it <npm-container> tail -n 100 /data/logs/nginx/error.log

# Or read it from the host volume
tail -n 100 ./data/logs/nginx/error.log
```

Look for the upstream name and the failure type. `host not found in upstream "app:3000"` points at DNS. `connect() failed (111: Connection refused) while connecting to upstream` points at the port or bind address.

## Reproduce the failure from inside the container

The browser's view is irrelevant here; what matters is what the NPM container can see. Reproduce the lookup and the connection from the same network namespace Nginx uses.

```bash
# 1. Does the upstream name resolve from inside NPM?
docker exec -it <npm-container> getent hosts app

# 2. Can NPM open a TCP connection to the upstream port?
docker exec -it <npm-container> sh -c 'nc -zv app 3000' 2>&1

# 3. If the backend is on the Docker host, test the host gateway name
docker exec -it <npm-container> getent hosts host.docker.internal

# 4. Confirm what the backend is actually listening on, on the host
ss -lntp | grep -E ':(3000|8080|443)'
```

If step 1 returns nothing, the problem is name resolution: the upstream is on a different Docker network, the container name changed, or the backend container is stopped. If step 1 succeeds and step 2 fails, the name is fine and the port is wrong or the service is bound to loopback only.

A common variant: the backend publishes `127.0.0.1:3000:3000`. That is reachable from the host but not from the NPM container, which arrives over the bridge network. Publish on `0.0.0.0` or attach both containers to a shared network and address the backend by service name.

## Repair steps, in order of least disruption

1. **Confirm the backend is running and healthy.** `docker compose ps` should show it as running, and its own logs should show it bound to a port. A backend that crashes on boot will produce a 502 that looks like a proxy fault.
2. **Fix the upstream address in the proxy host.** In the NPM UI, open **Hosts → Proxy Hosts**, edit the host, and check **Forward Hostname / IP** and **Forward Port**. Use the container/service name only if both containers share a network; otherwise use the host's LAN IP or `host.docker.internal`.
3. **Match the scheme.** If the backend serves plain HTTP, leave the scheme as HTTP. Pointing NPM at an HTTPS backend that only speaks HTTP produces a 502 with an SSL handshake error in the log. This is the same class of mistake covered in [Nginx Proxy Manager 502: Check the Upstream Before the Certificate](/guides/nginx-proxy-manager-ssl-help/).
4. **Fix DNS for the container.** If the name resolves on the host but not in the container, set explicit DNS servers in `docker-compose.yml` under the NPM service (`dns: [1.1.1.1, 9.9.9.9]`) and recreate the container. Docker's embedded DNS only knows names on shared user-defined networks.
5. **Handle start order.** If the 502 appears only after a reboot, add `depends_on` with a healthcheck to the backend, or accept that NPM may need a reload once the backend is up. A reload is enough: `docker exec <npm-container> nginx -s reload`.
6. **Check for a port mismatch introduced by an edit.** A backend moved from 3000 to 8080 without updating the proxy host is the single most common cause. The dedicated walkthrough for that case is [Nginx Proxy Manager 502 After Restart: Fix the Upstream Port Mismatch](/guides/nginx-proxy-manager-ssl-help-nginx-proxy-manager-502-bad-gateway-1794652146-3/).

After each change, save the host in the UI. NPM regenerates the config and reloads Nginx automatically; if it does not, run the reload command above and re-read the error log.

## Verification pass condition

Treat the repair as complete only when all of these hold:

- `docker exec -it <npm-container> getent hosts <upstream>` returns an address.
- `docker exec -it <npm-container> nc -zv <upstream> <port>` reports success.
- `curl -sS -o /dev/null -w '%{http_code}\n' https://your-host.example.com` returns a 2xx or 3xx, not 502.
- The error log shows no new `host not found in upstream` or `connect() failed` lines after the test request.
- A full restart of the stack (`docker compose down && docker compose up -d`) still yields a working response, which is the actual condition you were debugging.

If the response is correct but the browser still shows a warning, the problem has moved to TLS. See [Nginx Proxy Manager SSL Certificate Not Working: When the Browser Still Distrusts It](/guides/nginx-proxy-manager-ssl-help-nginx-proxy-manager-ssl-certificate-no-1794652153-4/).

## Backup and rollback

Before editing proxy hosts, export a copy of the data directory so you can restore a known-good state.

```bash
# Back up the NPM data volume (adjust the path to your compose file)
tar -czf npm-data-$(date +%F-%H%M).tar.gz ./data

# Roll back: stop the stack, restore, start again
docker compose down
mv ./data ./data.broken
tar -xzf npm-data-YYYY-MM-DD-HHMM.tar.gz
docker compose up -d
```

The database (`/data/database.sqlite`) and the generated configs under `/data/nginx/` are both inside that archive. Restoring the whole directory reverts proxy hosts, certificates, and access lists together, so keep the archive until the verification pass above succeeds.

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

## FAQ

### Why does the 502 appear only after a restart and not before?

Because the upstream name was resolved and cached while the backend was already running. After a restart, NPM may start before the backend, or the backend may come up on a different container IP that the old resolution no longer matches. Confirm with `getent hosts` inside the container right after boot; if it fails, the fix is start ordering or explicit DNS, not the proxy host itself.

### Should I use a container name, a hostname, or an IP as the Forward Hostname?

Use a container or service name only when NPM and the backend share a user-defined Docker network. Use the host's LAN IP or `host.docker.internal` when the backend runs outside that network. Avoid `localhost` and `127.0.0.1`: inside the NPM container those point at NPM itself, which is a frequent cause of a 502 that survives every restart.

### The log says the upstream resolves, but I still get 502. What next?

Resolution is only half the path. Check the port with `nc -zv` from inside the container, confirm the backend binds to `0.0.0.0` rather than loopback, and verify the scheme matches what the backend speaks. A backend that serves HTTP but is addressed as HTTPS will fail the handshake and surface as a 502.

### Can a certificate problem cause a 502 after restart?

Not directly. Certificate failures produce browser trust errors or handshake errors, not a gateway error, unless NPM is configured to talk HTTPS to a backend that does not support it. If you are also seeing renewal or challenge failures, work through [Nginx Proxy Manager Certbot Renewal Failed: A Step-by-Step Diagnosis](/guides/nginx-proxy-manager-ssl-help-nginx-proxy-manager-certbot-renewal-fa-1794659702-6/) separately from the 502.

## When the environment is more complex

Multiple Docker networks, a reverse proxy in front of NPM, or split DNS between the host and containers make this harder to isolate by hand. The [diagnostic kit](/diagnostic-kit/) collects the resolution, port, and log evidence in one pass so you are not guessing which layer failed. If you would rather have the resolution path reviewed directly, you can [book a consultation](/#consult) and bring the output with you.
