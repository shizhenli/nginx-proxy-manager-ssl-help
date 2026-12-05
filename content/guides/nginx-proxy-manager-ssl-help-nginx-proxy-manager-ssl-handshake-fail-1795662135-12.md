---
title: "Nginx Proxy Manager SSL Handshake Failed: When the Certificate Exists but the Browser Still Refuses"
description: "Certificate issued in NPM but browser shows SSL handshake failed? Check the proxy host's SSL settings and force a clean handshake test."
seo_title: "Nginx Proxy Manager SSL Handshake Failed: Fix Browser Trust"
seo_description: "Certificate issued in NPM but browser shows SSL handshake failed? Check the proxy host's SSL settings and force a clean handshake test."
keywords:
  - "nginx proxy manager ssl handshake failed"
date: 2026-12-05T09:02:11+08:00
publishDate: 2026-12-05T09:02:11+08:00
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

You have a certificate in Nginx Proxy Manager, but the browser still reports an SSL handshake failure or trust error, and you want to know why before changing anything else.

## Check the proxy host SSL configuration

Open the proxy host in NPM and confirm the SSL tab. The certificate must be selected in the SSL Certificate dropdown, not merely present in the certificate list. Also verify that Force SSL is enabled and that HTTP/2 Support is on only if your upstream and client both handle it. A common cause of **nginx proxy manager ssl handshake failed** is a certificate attached to the wrong proxy host or a host still serving the default snakeoil certificate. After saving, NPM reloads nginx automatically; if it does not, use the reload action in the UI.

## Interpret the handshake result

From a terminal, run:

`openssl s_client -connect your.domain.com:443 -servername your.domain.com`

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

Look for `Verify return code: 0 (ok)` and a certificate chain that matches your domain. If you see `unable to get local issuer certificate` or a self-signed subject, the browser is correctly rejecting the chain. If the connection is refused entirely, the proxy host is not listening on 443.

## Verification test

Browse to `https://your.domain.com` in a private window. A padlock with no warning means trust is restored. If the warning persists, compare the certificate serial shown in the browser with the one in NPM; a mismatch means another service is answering on port 443.

## Rollback note

If a recent SSL setting change caused the failure, revert that proxy host to its previous certificate and disable Force SSL until the handshake test passes again. For guided diagnosis, [ask for help](/#consult).
