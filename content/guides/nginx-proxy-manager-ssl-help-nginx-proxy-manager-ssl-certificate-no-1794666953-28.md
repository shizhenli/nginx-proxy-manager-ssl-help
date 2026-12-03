---
title: "Certificate Issued but Browser Still Distrusts It: Check the Upstream TLS Mode"
description: "Your NPM certificate is issued but the browser still shows a trust error. Check the upstream scheme setting and run a quick verification test to restore trust."
seo_title: "Nginx Proxy Manager SSL Certificate Not Working: Fix Browser Trust Error"
seo_description: "Your NPM certificate is issued but the browser still shows a trust error. Check the upstream scheme setting and run a quick verification test to restore trust."
keywords:
  - "nginx proxy manager ssl certificate not working"
date: 2026-11-29T09:01:47+08:00
lastmod: 2026-11-29T21:23:18+08:00
publishDate: 2026-11-29T09:01:47+08:00
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

You have a certificate in Nginx Proxy Manager, but the browser still warns that the connection is not trusted or the handshake fails. Separate the **browser-to-NPM** TLS layer from the **NPM-to-upstream** proxy layer: an upstream scheme mismatch normally produces a 502/connection error, not a browser certificate warning.

## Check the public certificate and hostname first

Confirm the DNS name in the browser resolves to the NPM entry point and that the proxy host has the expected certificate attached. Inspect the certificate the browser actually receives:

```bash
curl -Iv https://your.domain.example
```

Check the subject/SAN contains the hostname, the chain is complete, and the connection reaches NPM (not an older server or a different proxy). If the browser reports a name mismatch, expired certificate, or incomplete chain, fix the public certificate/DNS/proxy-host binding before touching the upstream scheme.

## Then check the upstream separately

Open the proxy host in NPM and check the forwarding scheme and port. If the backend only listens on HTTP, the scheme must be `http`; setting `https` to a non-TLS backend usually causes a 502 or proxy connection error. Test the upstream from the NPM host:

```bash
curl -Iv http://backend-host:port
```

Do not use the browser's certificate warning as evidence that the upstream scheme is wrong. The browser never validates the upstream certificate directly; it only sees what NPM serves.

## Verification test

Run the public `curl -Iv` again: it should show a trusted certificate for your hostname and an HTTP response from NPM. Then load the site in a fresh browser profile and confirm the service content. If the public certificate is valid but the page returns 502, diagnose the upstream scheme/port separately. If the certificate is still untrusted, return to the public DNS/certificate/chain checks.

## Rollback note

If changing the upstream scheme breaks the service, restore the previous scheme and confirm the site loads over HTTP through NPM before retrying. Keep a note of the original proxy-host settings. For a controlled diagnosis, include the public `curl -Iv` output, the proxy-host scheme/port, and the upstream test result in your request.

Official references: [Nginx HTTPS servers](https://nginx.org/en/docs/http/configuring_https_servers.html) and [proxy_pass](https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_pass).

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

[Ask for help](/#consult).
