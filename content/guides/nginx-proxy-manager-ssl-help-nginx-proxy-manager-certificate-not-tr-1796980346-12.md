---
title: "Nginx Proxy Manager Certificate Not Trusted: The Upstream Check You Missed"
description: "Certificate issued in NPM but the browser still distrusts it? Run this one upstream check to confirm whether the proxy or the backend is breaking trust."
seo_title: "Nginx Proxy Manager Certificate Not Trusted: Fix the Upstream Check"
seo_description: "Certificate issued in NPM but the browser still distrusts it? Run this one upstream check to confirm whether the proxy or the backend is breaking trust."
keywords:
  - "nginx proxy manager certificate not trusted"
date: 2026-12-18T11:02:03+08:00
publishDate: 2026-12-18T11:02:03+08:00
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

You have a certificate issued in Nginx Proxy Manager, but the browser still shows a trust or handshake error, and you are stuck at the certificate is issued but the browser does not trust it step.

## Check the Upstream Scheme First

Open the proxy host in NPM and look at the Scheme field. If your backend service serves plain HTTP, the Scheme must be http. If it serves HTTPS with its own self-signed certificate, the Scheme must be https and you must enable the SSL option for the upstream. A mismatch here is the most common cause of **nginx proxy manager certificate not trusted** reports, because NPM forwards the request to a backend that cannot complete the handshake.

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

Interpret the result exactly: Scheme http against an HTTPS-only backend produces a 502 or a blank page, not a trust error. Scheme https against a plain HTTP backend produces a handshake failure in the browser even though the NPM certificate is valid. If the Scheme is correct, move to the next check.

## Confirm Which Certificate the Browser Sees

Click the padlock, open the certificate viewer, and read the Issuer and Subject. If the Issuer is your NPM Let's Encrypt certificate and the Subject matches your hostname, NPM is serving the right certificate and the problem is upstream. If the Issuer is a self-signed name or the backend container name, NPM is passing the backend certificate through, which confirms the Scheme or SSL setting is wrong.

## Verification Test

From a terminal, run: curl -vk https://your-hostname. Read the certificate chain in the output. A valid chain ends with your public CA. A self-signed or container-name issuer means the upstream is leaking through.

## Rollback Note

Before changing the Scheme, note the current value. If the edit makes things worse, restore it and save, then retest with curl before touching anything else. If the checks above do not resolve it, [Ask for help](/#consult) with the curl output and your proxy host settings.
