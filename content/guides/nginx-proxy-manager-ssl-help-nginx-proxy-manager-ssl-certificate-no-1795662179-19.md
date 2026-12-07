---
title: "Nginx Proxy Manager SSL Certificate Not Working: Verify the Served Chain Before You Reissue"
description: "Certificate exists in NPM but the browser still shows a trust or handshake error. Check the served certificate chain, verify with openssl, and roll back safely."
seo_title: "Nginx Proxy Manager SSL Certificate Not Working: Chain Check"
seo_description: "Certificate exists in NPM but the browser still shows a trust or handshake error. Check the served certificate chain, verify with openssl, and roll back safely."
keywords:
  - "nginx proxy manager ssl certificate not working"
date: 2026-12-07T11:02:02+08:00
publishDate: 2026-12-07T11:02:02+08:00
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

You have a certificate issued in Nginx Proxy Manager, but the browser still shows a trust or handshake error, and you want to confirm what the proxy is actually serving before changing anything.

## Check the served chain, not the stored certificate

Open the proxy host in NPM and confirm the SSL tab shows the expected certificate and that Force SSL is enabled. Then test from a terminal against the hostname, not the container:

```
openssl s_client -connect your.domain:443 -servername your.domain -showcerts
```

Read the output in order. The first certificate must match the hostname in the Subject or SAN field. If the first certificate is a different hostname or a default snakeoil certificate, NPM is not attaching the certificate to that host. If the chain shows only one certificate and the browser reports an incomplete chain, the intermediate is missing. If the handshake fails before any certificate appears, the listener or port mapping is wrong.

## Verification test

Run the same command with `-verify_return_error` and confirm the final line reports `Verify return code: 0 (ok)`. Then load the site in a private window to rule out cached HSTS or an old certificate. A clean result here means the issue is client-side trust, not the NPM certificate.

## Rollback and recovery

Before editing the proxy host, note its current settings. If a change makes HTTPS unavailable, restore the previous certificate selection and save; NPM reloads the configuration without a restart. Keep the old certificate in the list until the new chain verifies.

If the chain still looks correct but the browser refuses it, this is where a second set of eyes saves time:

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

[Ask for help](/#consult). Most cases of **nginx proxy manager ssl certificate not working** end at a mismatched chain or a host not bound to the certificate.
