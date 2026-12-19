---
title: "Nginx Proxy Manager 502: Check the Upstream Before the Certificate"
description: "Diagnose Nginx Proxy Manager 502 errors by testing the upstream first, then WebSocket headers, ports, and TLS. Includes logs, commands, and rollback."
seo_title: "Nginx Proxy Manager 502: Upstream and WebSocket Checks"
seo_description: "Diagnose Nginx Proxy Manager 502 errors by testing the upstream first, then WebSocket headers, ports, and TLS. Includes logs, commands, and rollback."
keywords:
  - "nginx proxy manager 502"
date: "2026-11-13"
publishDate: "2026-11-13"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

A 502 Bad Gateway in Nginx Proxy Manager almost always means the proxy could not get a valid response from the upstream it was told to forward to. The certificate is rarely the cause: TLS problems usually produce browser warnings or handshake errors, not a 502. When you see **nginx proxy manager 502**, treat it as an upstream reachability problem first and only then look at SSL settings.

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

## Quick triage: match the signal to the likely cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| 502 on every request, backend container running | Wrong forward hostname or port in the proxy host | Compare the proxy host's Forward Port with the container's published port |
| 502 only after a restart or reboot | Upstream DNS name no longer resolves inside the NPM container | `docker exec` into NPM and resolve the hostname |
| 502 on WebSocket endpoints only, normal pages load | Missing `Upgrade`/`Connection` headers or wrong scheme | Check the WebSocket Support toggle and the upstream protocol |
| 502 with `connect() failed (111: Connection refused)` in the log | Nothing is listening on that port, or it listens on loopback only | Test the port from inside the NPM container |
| 502 with `upstream timed out` | Backend is alive but slow or blocked | Check backend logs and response time directly |
| 502 on HTTPS upstreams only | Upstream speaks HTTP, or its certificate is rejected | Test with `curl -k` against the upstream |

## Where the evidence lives

Nginx Proxy Manager runs as a container. Its generated configuration is written to `/data/nginx/proxy_host/*.conf` inside the container, which maps to the `data` volume on the host (commonly `/opt/nginx-proxy-manager/data` or `./data` next to your compose file). Access and error logs are in `/data/logs/`, with per-host files named after the proxy host ID.

Start by reading the error log for the failing host:

```bash
# List proxy host configs and logs
docker exec -it nginx-proxy-manager ls /data/nginx/proxy_host
docker exec -it nginx-proxy-manager ls /data/logs

# Tail the error log for a specific host ID
docker exec -it nginx-proxy-manager tail -n 100 /data/logs/proxy-host-3_error.log
```

Typical lines and what they mean:

```text
connect() failed (111: Connection refused) while connecting to upstream
no live upstreams while connecting to upstream
upstream timed out (110: Connection timed out) while connecting to upstream
SSL_do_handshake() failed (SSL: error:...) while SSL handshaking to upstream
```

The first two point at reachability or naming. The third points at a slow or hung backend. The fourth means the upstream is configured as HTTPS but is not speaking valid TLS on that port.

## Reproduce the failure from inside the proxy

Testing from your laptop tells you little, because the NPM container has its own network namespace and DNS. Reproduce the request from inside the container:

```bash
# Resolve the upstream name as NPM sees it
docker exec -it nginx-proxy-manager getent hosts backend

# Test the upstream port directly (HTTP)
docker exec -it nginx-proxy-manager curl -sv http://backend:8080/ -o /dev/null

# Test an HTTPS upstream, ignoring certificate validation for diagnosis only
docker exec -it nginx-proxy-manager curl -skv https://backend:8443/ -o /dev/null
```

If `getent hosts` returns nothing, the name is not resolvable from the container. If it resolves but `curl` reports connection refused, nothing is listening on that port from the container's point of view. If `curl` succeeds but the browser still shows 502, the problem is in the proxy host configuration, not the backend.

Also confirm the generated config matches what you entered in the UI:

```bash
docker exec -it nginx-proxy-manager cat /data/nginx/proxy_host/3.conf
```

Look at the `proxy_pass` line. A mismatch between the hostname or port there and the actual listener is the single most common cause of a 502.

## Fix the upstream before touching SSL

Work through these in order and re-test after each change.

1. **Confirm the backend is running and listening.** On the host, check `docker ps` or `ss -tlnp` and verify the port is published. A container that listens on `127.0.0.1` inside its own namespace is not reachable from another container.
2. **Use a name both containers can resolve.** If NPM and the backend share a Docker network, the service name works. If they do not, either attach them to the same network or use the host's LAN IP. Loopback addresses and `localhost` inside the NPM container refer to NPM itself.
3. **Match the port exactly.** The Forward Port in the proxy host must be the port the backend listens on inside the network, not necessarily the port you type in your browser. This is a frequent cause after a compose file edit; see [Nginx Proxy Manager 502 After Restart: Fix the Upstream Port Mismatch](/guides/nginx-proxy-manager-ssl-help-nginx-proxy-manager-502-bad-gateway-1794652146-3/) for the step-by-step comparison.
4. **Set the scheme correctly.** Enable the scheme toggle only if the upstream actually serves HTTPS. If it does, and the certificate is self-signed, either trust it or accept that NPM will reject it; do not enable HTTPS to "fix" a 502.
5. **Enable WebSocket Support for WebSocket endpoints.** In the proxy host, turn on WebSocket Support. Without it, the upgrade headers are not forwarded and WebSocket clients fail while ordinary pages load. If you see `nginx proxy manager websocket connection failed` in the browser console alongside a 502, this is the first thing to check.
6. **Save and reload.** NPM regenerates the config on save. If the UI save does not take effect, restart the container: `docker restart nginx-proxy-manager`.

If the failure appears specifically after a reboot and the name no longer resolves, work through [Nginx Proxy Manager 502 After Restart: Verify the Upstream Resolves](/guides/nginx-proxy-manager-ssl-help-nginx-proxy-manager-502-after-restart-1794659688-2/), which covers DNS and network ordering issues.

## Verification pass condition

A repair is complete when all of the following hold:

- `docker exec -it nginx-proxy-manager curl -s -o /dev/null -w "%{http_code}" http://backend:PORT/` returns a 2xx or 3xx status.
- The browser request through the proxy host returns the expected page, not 502.
- `/data/logs/proxy-host-N_error.log` shows no new `connect() failed` or `upstream timed out` lines after a fresh request.
- For WebSocket endpoints, the browser console shows a successful upgrade (101) rather than a failed connection.

If the page loads but the browser still distrusts the certificate, that is a separate issue covered in [Nginx Proxy Manager SSL Certificate Not Working: When the Browser Still Distrusts It](/guides/nginx-proxy-manager-ssl-help-nginx-proxy-manager-ssl-certificate-no-1794652153-4/).

## Backup and rollback

Before editing a proxy host, export it. In the NPM UI, open the proxy host, use the three-dot menu, and choose to download the configuration, or copy the generated file:

```bash
cp /data/nginx/proxy_host/3.conf /root/npm-backup-3.conf
docker exec -it nginx-proxy-manager cp /data/nginx/proxy_host/3.conf /data/nginx/proxy_host/3.conf.bak
```

If a change makes things worse, restore the previous values in the UI (hostname, port, scheme, WebSocket toggle) and save. If the UI is unreachable, restore the file and reload:

```bash
docker exec -it nginx-proxy-manager cp /data/nginx/proxy_host/3.conf.bak /data/nginx/proxy_host/3.conf
docker exec -it nginx-proxy-manager nginx -t
docker exec -it nginx-proxy-manager nginx -s reload
```

Always run `nginx -t` before reloading so a syntax error does not take down other hosts.

## FAQ

### Why does Nginx Proxy Manager show 502 instead of a certificate error?

Because the proxy reached the point of forwarding the request and the upstream did not answer. Certificate problems occur during the TLS handshake with the client and produce browser warnings or connection resets, not a gateway error. If you see 502, test the upstream first.

### Why do WebSocket connections fail with 502 while normal pages work?

The WebSocket Support toggle is off, or the upstream is not actually a WebSocket server on that path. Enable WebSocket Support in the proxy host, confirm the path and port, and check the browser console for the upgrade request. A 502 on the upgrade usually means the upstream closed the connection.

### The backend works from my laptop but NPM returns 502. Why?

NPM runs in its own container network. `localhost` and `127.0.0.1` inside that container point to NPM, not your host. Use the container or service name on a shared Docker network, or the host's LAN IP, and verify with `getent hosts` and `curl` from inside the container.

### Do I need to change SSL settings to fix a 502?

No. Changing SSL settings will not fix an unreachable upstream and can introduce redirect loops. Fix the hostname, port, scheme, and WebSocket toggle first. Only revisit SSL after the upstream returns a valid response.

## When the simple checks are not enough

If the upstream resolves and responds from inside the container but the 502 persists, the problem is usually network topology, multiple proxies in the path, or a firewall rule between containers. For environments with several networks, VLANs, or an external load balancer in front of NPM, the [diagnostic kit](/diagnostic-kit/) provides a structured way to capture the relevant state. If you would rather walk through it with someone, you can [book a consultation](/#consult) and bring the error log and the output of the commands above.
