---
title: "Nginx Proxy Manager Certificate Not Trusted: Fix the Chain Before You Reissue"
description: "Certificate issued in NPM but the browser still shows a trust or handshake error? Check the served certificate chain and fix it without reissuing."
seo_title: "Nginx Proxy Manager Certificate Not Trusted: Diagnose the Chain"
seo_description: "Certificate issued in NPM but the browser still shows a trust or handshake error? Check the served certificate chain and fix it without reissuing."
keywords:
  - "nginx proxy manager certificate not trusted"
date: 2026-12-11T11:02:04+08:00
publishDate: 2026-12-11T11:02:04+08:00
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

You have a certificate issued in NPM, but the browser still shows a trust or handshake error, and you have not yet completed a controlled diagnosis.

## Check What the Browser Actually Receives

Do not trust the NPM dashboard alone. From a machine outside your LAN, run:

`openssl s_client -connect your.domain:443 -servername your.domain -showcerts`

Read the output in order. The first certificate must match your domain. Then count the certificates in the chain. A common cause of **nginx proxy manager certificate not trusted** is a missing intermediate certificate: the leaf is served, but the issuer chain is incomplete, so the browser cannot build a path to a trusted root.

Interpretation: if `verify return code` is not 0, note the exact code. Code 21 means unable to verify the first certificate, which usually points to a missing intermediate. If the chain shows only one certificate, that confirms it.

## Fix the Served Chain

In NPM, open the proxy host, edit the SSL tab, and confirm the certificate selected is the one you expect. If you imported a custom certificate, ensure the full chain file includes the intermediate below the leaf, in that order. Save and wait for NPM to reload.

## Verification Test

Re-run the openssl command. You want `verify return code: 0 (ok)` and at least two certificates in the chain. Then reload the site in a private window.

## Rollback Note

Before changing certificate files, export or copy the current certificate and key. If the site breaks, restore the previous files and reselect the original certificate in the proxy host, then save.

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

If the chain looks correct but the error persists, [ask for help](/#consult) with the openssl output.
