---
title: "Nginx Proxy Manager Certificate Renewal: When the Browser Still Doesn't Trust It"
description: "Troubleshoot Nginx Proxy Manager certificate renewal when the browser still shows a trust error. Check the served chain, verify with openssl, and recover safely."
seo_title: "Nginx Proxy Manager Certificate Renewal: Browser Trust Fix"
seo_description: "Troubleshoot Nginx Proxy Manager certificate renewal when the browser still shows a trust error. Check the served chain, verify with openssl, and recover safely."
keywords:
  - "nginx proxy manager certificate renewal"
date: 2026-11-30T11:02:03+08:00
publishDate: 2026-11-30T11:02:03+08:00
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

You renewed the certificate in Nginx Proxy Manager, but the browser still shows a trust or handshake error, so you want a controlled diagnosis before changing anything else.

## Check What the Browser Actually Receives

Open the site in a private window and inspect the certificate details. Note the issuer and the validity dates. If the issuer is not the expected CA or the dates are old, the proxy is still serving a stale certificate. In NPM, open the proxy host and confirm the renewed certificate is selected, then save and wait a few seconds. If the dates match the renewal but trust still fails, the issue is the chain, not the leaf.

## Verify the Served Chain

From a machine outside the container, run:

`openssl s_client -connect your.domain:443 -servername your.domain -showcerts`

Look for `Verify return code: 0 (ok)`. A non-zero code such as 20 means the intermediate is missing or wrong. Count the certificates printed: a leaf alone is a common cause. If the chain is incomplete, re-download the full chain from your CA and re-import it in NPM, then re-run the command.

## Confirm Renewal Did Not Revert

If the proxy host points to an old certificate after a restart or edit, the renewal appears successful but is not served. Re-select the current certificate, save, and repeat the openssl test. This is the usual failure during **nginx proxy manager certificate renewal**.

## Verification Test

Reload the site in a private window. The padlock should appear with the renewed dates, and openssl should return code 0. If either check fails, stop and capture the output.

## Rollback Note

Before re-importing, export the working certificate and key. If the new chain breaks HTTPS, restore the previous files and re-select the old certificate so the service stays reachable.

If the chain still fails after these checks,

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

[Ask for help](/#consult) with the openssl output.
