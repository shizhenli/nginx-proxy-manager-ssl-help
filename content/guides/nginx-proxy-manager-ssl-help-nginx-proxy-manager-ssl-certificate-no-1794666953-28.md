---
title: "Certificate Issued but Browser Still Distrusts It: Check the Upstream TLS Mode"
description: "Your NPM certificate is issued but the browser still shows a trust error. Check the upstream scheme setting and run a quick verification test to restore trust."
seo_title: "Nginx Proxy Manager SSL Certificate Not Working: Fix Browser Trust Error"
seo_description: "Your NPM certificate is issued but the browser still shows a trust error. Check the upstream scheme setting and run a quick verification test to restore trust."
keywords:
  - "nginx proxy manager ssl certificate not working"
date: 2026-11-29T09:01:47+08:00
publishDate: 2026-11-29T09:01:47+08:00
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

You have a certificate in Nginx Proxy Manager, but the browser still warns that the connection is not trusted or the handshake fails. This usually means NPM is reaching your self-hosted service over plain HTTP while the browser is being served a certificate that does not match the upstream response, or the proxy host is still forcing HTTPS to a backend that cannot speak TLS.

## Check the upstream scheme

Open the proxy host in NPM and look at the scheme for your forwarding destination. If your self-hosted service only listens on HTTP, the scheme must be http, not https. A mismatch here can produce a certificate that exists but is not trusted by the browser because the handshake is interrupted before the certificate is validated. Save the change and wait a few seconds for NPM to reload.

## Interpret the result

If the scheme was https and your backend has no valid TLS listener, switching to http should stop the trust error. If the scheme was already http, move on: confirm the certificate is attached to the correct proxy host and that the domain in the browser matches the certificate's common name or SAN exactly.

## Verification test

From a terminal, run: curl -Iv https://your.domain.example. A successful result shows a line like SSL certificate verify ok and an HTTP response from your service. A failure shows certificate verify failed or a handshake error, which points back to the upstream scheme or a hostname mismatch.

## Rollback note

If changing the scheme breaks the service, revert to the previous setting and confirm the site loads over HTTP before retrying. For a controlled diagnosis,

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

[Ask for help](/#consult).

This one check resolves most cases of **nginx proxy manager ssl certificate not working** when the certificate itself is already issued.
