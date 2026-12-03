---
title: "Nginx Proxy Manager Certificate Not Trusted: Check the Chain Before You Reissue"
description: "Certificate exists in NPM but the browser still shows a trust error? Check the served chain, verify with OpenSSL, and roll back safely."
seo_title: "Nginx Proxy Manager Certificate Not Trusted: Check the Chain Before You Reissue"
seo_description: "Certificate exists in NPM but the browser still shows a trust error? Check the served chain, verify with OpenSSL, and roll back safely."
keywords:
  - "nginx proxy manager certificate not trusted"
date: 2026-12-02T11:01:59+08:00
publishDate: 2026-12-02T11:01:59+08:00
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

You have a certificate issued in Nginx Proxy Manager, but the browser still warns that the connection is not trusted or fails the handshake.

## Confirm what the browser actually receives

Open the site in a private window. If the error names the certificate as untrusted rather than mismatched, the certificate is being served but its chain is incomplete. Click the certificate details and check the issuer. A chain that stops at your leaf certificate, with no intermediate listed, is the usual cause of an **nginx proxy manager certificate not trusted** result even though NPM shows the certificate as issued.

## Check the served chain directly

From a terminal, run:

`openssl s_client -connect your.domain:443 -servername your.domain -showcerts`

Count the certificates printed between BEGIN and END. One certificate means only the leaf is served; two or more means an intermediate is included. If only one appears, NPM is not sending the full chain.

## Fix and verify

In NPM, open the proxy host, edit the SSL tab, and reselect the certificate so the full chain is applied. Save and wait for the container to reload. Re-run the OpenSSL command and confirm at least two certificates are returned. Then reload the site in the private window; the trust warning should be gone.

## Rollback note

If the site breaks after reselecting, switch the proxy host back to the previous certificate entry and save. HTTPS should return immediately, letting you compare chain output before trying again.

If the chain still looks incomplete after reselecting, the certificate files themselves may be missing the intermediate.

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

[Ask for help](/#consult) with your OpenSSL output before reissuing.
