---
title: "Certificate Issued but Browser Still Distrusts It: Check the NPM Proxy Host's SSL Tab"
description: "Certificate exists in NPM but the browser still shows a trust error. Check the Proxy Host SSL tab, verify the served certificate, and recover safely."
seo_title: "Nginx Proxy Manager Certificate Renewal: Browser Still Distrusts Issued Cert"
seo_description: "Certificate exists in NPM but the browser still shows a trust error. Check the Proxy Host SSL tab, verify the served certificate, and recover safely."
keywords:
  - "nginx proxy manager certificate renewal"
date: 2026-12-16T11:02:03+08:00
publishDate: 2026-12-16T11:02:03+08:00
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

You renewed the certificate in NPM, it appears issued, but the browser still shows a trust or handshake error. Here is a focused check to find out why.

## Confirm the Proxy Host Is Actually Using the New Certificate

Open Nginx Proxy Manager, go to Hosts > Proxy Hosts, and edit the affected host. On the SSL tab, confirm the correct certificate is selected in the SSL Certificate dropdown. A common cause after **nginx proxy manager certificate renewal** is that the proxy host still points to an old or deleted certificate entry even though a new one exists. If the dropdown shows a stale name, select the newly issued certificate, save, and wait for NPM to reload.

## Check What the Server Really Serves

From a terminal, run:

`openssl s_client -connect yourdomain.com:443 -servername yourdomain.com </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates`

Interpret the result: the subject should match your domain, the issuer should be the CA you expect, and the dates should cover today. If the dates are expired or the subject is wrong, the proxy host is not serving the renewed certificate. If the output is correct, the problem is likely client-side trust or an intermediate chain issue, not issuance.

## Verification Test

Browse to the site in a private window and inspect the certificate in the browser. The padlock should show a valid chain with no warnings. Also test with `curl -vI https://yourdomain.com` and confirm no certificate verify error appears.

## Rollback Note

Before changing the SSL selection, note the previous certificate name. If the site breaks, reselect the prior certificate and save to restore service, then investigate the renewal entry separately.

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

If these checks do not resolve it, [Ask for help](/#consult) with the openssl output and a screenshot of the SSL tab.
