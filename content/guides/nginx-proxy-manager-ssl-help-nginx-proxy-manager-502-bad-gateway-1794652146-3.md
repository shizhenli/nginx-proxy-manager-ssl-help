---
title: "502 Bad Gateway After Editing a Proxy Host: Port Mismatch Fix"
description: "Trace a 502 that starts right after you edit a proxy host: compare the saved upstream port, the live nginx config, and the backend listener, then roll back."
seo_title: "502 Bad Gateway After Proxy Host Edit: Fix Port Mismatch"
seo_description: "Trace a 502 that starts right after you edit a proxy host: compare the saved upstream port, the live nginx config, and the backend listener, then roll back."
keywords:
  - "nginx proxy manager 502 bad gateway"
date: "2026-11-14T19:23:55+08:00"
publishDate: "2026-11-14T19:23:55+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

A **nginx proxy manager 502 bad gateway** that appears immediately after you save an edit to a proxy host is almost always a port mismatch: the Forward Hostname and Forward Port stored in Nginx Proxy Manager no longer point at the port your backend is actually listening on. The certificate is usually fine, the container is usually running, and the browser error says nothing about ports. This guide walks through confirming that mismatch before you touch anything else, so you do not waste time reissuing certificates for a routing problem.

## Quick triage: what the 502 is telling you

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| 502 appears only after saving a proxy host edit | Forward Port saved with a typo or stale value | Proxy Hosts list, then the Edit dialog's Forward Port field |
| 502 for one host, other hosts on the same NPM instance work | Single-host upstream config, not nginx-wide | `docker exec` into NPM and read that host's `.conf` file |
| 502 with `connect() failed (111: Connection refused)` in the error log | Nothing is listening on the configured port | `ss -ltnp` on the backend host |
| 502 with `no live upstreams` or a hostname error | Forward Hostname does not resolve from inside the NPM container | `getent hosts` or `nslookup` from inside the container |
| 502 with a timeout instead of a refusal | Backend is reachable but slow or blocked by a firewall | `curl -v` against the upstream from the NPM container |
| 502 that started after a container restart, not an edit | Backend came back on a different port or IP | Compare `docker ps` port mappings with the saved host settings |

## Confirm the mismatch before changing anything

Start from the Nginx Proxy Manager admin UI at `http://<npm-host>:81`. Open **Hosts → Proxy Hosts** and note the domain, Forward Hostname, and Forward Port for the failing entry. Do not edit yet.

The saved value in the database and the value rendered into nginx can drift apart if a save failed partway or if the container was restarted mid-write. Read the generated config directly. Nginx Proxy Manager writes one file per host under `/data/nginx/proxy_host/` inside the container, which maps to the `data` volume on the host.

```bash
# List generated proxy host configs
docker exec -it nginx-proxy-manager ls -l /data/nginx/proxy_host/

# Show the upstream block for a specific host file
docker exec -it nginx-proxy-manager grep -n "proxy_pass" /data/nginx/proxy_host/12.conf

# Show the server_name so you know you have the right file
docker exec -it nginx-proxy-manager grep -n "server_name" /data/nginx/proxy_host/12.conf
```

The `proxy_pass` line is the authoritative upstream. If it reads `http://192.168.1.40:8081` while your backend listens on `8080`, you have found the fault. If it matches the UI value, the mismatch is between the UI value and reality, which is the next check.

Now verify what is actually listening on the backend host. Run this on the machine running the service, not inside the NPM container:

```bash
ss -ltnp | grep -E ':(80|443|3000|8000|8080|8081|9000)\b'
# or, if ss is unavailable
netstat -ltnp
```

Compare the listening port with the Forward Port. A service bound to `127.0.0.1:8080` is also a problem: NPM reaches the backend over the Docker network, so a loopback-only bind refuses connections even when the port number is right. Bind to `0.0.0.0` or the Docker bridge address instead.

Finally, test reachability from inside the NPM container. This is the same path nginx uses:

```bash
docker exec -it nginx-proxy-manager sh -c "curl -sv --max-time 5 http://192.168.1.40:8080/ 2>&1 | head -30"
```

A `Connection refused` confirms a port or bind problem. A hang points to a firewall or routing issue. A `200` or `301` means the upstream is healthy and the fault lies elsewhere, such as a hostname that resolves differently inside the container.

## Read the error log to classify the failure

The nginx error log names the failure mode precisely. It lives at `/data/logs/proxy-host-<id>_error.log` inside the container, or under the `logs` volume on the host.

```bash
docker exec -it nginx-proxy-manager tail -n 50 /data/logs/proxy-host-12_error.log
```

- `connect() failed (111: Connection refused)` — wrong port, wrong bind address, or the service is down.
- `host not found in upstream` — the Forward Hostname does not resolve from inside the container. Check DNS and container networking.
- `upstream timed out` — the port is open but the application is not answering in time. This is a different problem from a port mismatch.
- `no live upstreams` — every upstream in the pool failed its health check.

If the log shows a refusal and the port numbers disagree, stop here and fix the port. If the log shows a hostname error, work through [Nginx Proxy Manager 502 After Restart: Verify the Upstream Resolves](/guides/nginx-proxy-manager-ssl-help-nginx-proxy-manager-502-after-restart-1794659688-2/) before editing anything.

## Safe repair steps

1. **Back up the current state.** Copy the generated config and export the host settings so you can compare after the change.

```bash
docker exec -it nginx-proxy-manager cp /data/nginx/proxy_host/12.conf /data/nginx/proxy_host/12.conf.bak
docker exec -it nginx-proxy-manager cat /data/nginx/proxy_host/12.conf > ~/proxy-host-12-backup.conf
```

2. **Correct the Forward Port.** In **Hosts → Proxy Hosts**, click the three-dot menu on the failing host and choose **Edit**. Set Forward Hostname to the backend's reachable address and Forward Port to the port from your `ss` output. Leave the scheme as `http` unless the backend itself terminates TLS.

3. **Save and let NPM reload.** Saving triggers a config test and an nginx reload. Watch the container log for a reload confirmation or an error:

```bash
docker logs --tail 40 nginx-proxy-manager
```

4. **Re-test from inside the container.** Repeat the `curl` command above. You want a response code, not a refusal.

5. **Test through the proxy.** From your workstation:

```bash
curl -sI https://app.example.com/ | head -5
```

### Verification pass condition

The repair is complete when all three hold: the `proxy_pass` line in the generated config matches the listening port on the backend, the in-container `curl` returns an HTTP status line, and the external `curl -sI` returns a `2xx` or `3xx` with no 502. If the external test still returns 502 while the in-container test succeeds, the problem is upstream of nginx, not in the port setting.

### Rollback

If the edit makes things worse, restore the backup and reload:

```bash
docker exec -it nginx-proxy-manager cp /data/nginx/proxy_host/12.conf.bak /data/nginx/proxy_host/12.conf
docker exec -it nginx-proxy-manager nginx -t
docker exec -it nginx-proxy-manager nginx -s reload
```

A manual file restore does not update the database, so also revert the Forward Port in the UI to match. Otherwise the next save will overwrite your restored file with the broken value.

## When the port is right but the 502 persists

If the port matches and the in-container test succeeds, look at the layers around the proxy. A certificate problem will not cause a 502, but a redirect loop or a stale SSL setting can produce confusing browser errors that look similar. Work through [Nginx Proxy Manager 502: Check the Upstream Before the Certificate](/guides/nginx-proxy-manager-ssl-help/) to separate the two. If the browser reports a trust warning rather than a gateway error, see [Nginx Proxy Manager SSL Certificate Not Working: When the Browser Still Distrusts It](/guides/nginx-proxy-manager-ssl-help-nginx-proxy-manager-ssl-certificate-no-1794652153-4/).

For environments with multiple NPM instances, load balancers, or container networks that change addresses on restart, a single-host fix may not hold. The [diagnostic kit](/diagnostic-kit/) covers the checks that span hosts. If you would rather have the configuration reviewed directly, you can [request a consultation](/#consult).

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

## FAQ

### Why does the 502 only start after I edit a proxy host?

Because the edit is what changed the upstream. Nginx Proxy Manager renders the Forward Hostname and Forward Port into a `proxy_pass` directive on save. A typo, an autofilled value, or a port copied from an old deployment will point nginx at a socket where nothing is listening, and every request returns 502 until the value is corrected.

### Should the Forward Port be 80 or the application port?

Use the port the backend process actually listens on. If your app runs on 8080 behind no local web server, set 8080. Only use 80 when a web server such as Apache or nginx is listening on 80 on that host and forwarding to the app. Setting 80 when nothing binds to 80 produces a connection refusal.

### The port is correct but I still get 502. What next?

Check the bind address and the network path. A service bound to `127.0.0.1` is unreachable from the NPM container even on the right port. Then confirm the Forward Hostname resolves inside the container, and check for a firewall rule blocking the Docker bridge subnet. The error log distinguishes refusal, DNS failure, and timeout.

### Does changing the port require reissuing the SSL certificate?

No. The certificate covers the public domain name, not the upstream port. Changing the Forward Port does not invalidate it. If you are also changing the domain, that is a separate operation and the certificate must be reissued for the new name.
