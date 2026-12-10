---
title: "Nginx Proxy Manager Certificate Renewal: When the Browser Still Doesn't Trust the Certificate"
description: "Troubleshoot Nginx Proxy Manager certificate renewal when the browser still shows a trust error. Check certificate dates, chain, and SNI with clear steps."
seo_title: "Nginx Proxy Manager Certificate Renewal: When the Browser Still Doesn't Trust the Certificate"
seo_description: "Troubleshoot Nginx Proxy Manager certificate renewal when the browser still shows a trust error. Check certificate dates, chain, and SNI with clear steps."
keywords:
  - "nginx proxy manager certificate renewal"
date: 2026-12-10T09:01:11+08:00
publishDate: 2026-12-10T09:01:11+08:00
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

## Troubleshooting

You renewed the certificate in Nginx Proxy Manager, but the browser still shows a trust or handshake error. Start by confirming what the browser actually received. Open the site, click the padlock or warning icon, and view the certificate details. Check the validity dates: if the not-after date is in the past, the browser is still seeing an old certificate. Next, compare the common name and SAN entries with the hostname you typed. A mismatch means the certificate is valid but issued for a different name. Also inspect the issuer chain: a missing intermediate shows as an incomplete chain. If any of these checks fail, the renewal did not deploy correctly to the proxy host. In NPM, open the proxy host and confirm the new certificate is selected under SSL. Save and wait a few seconds. Then run a verification test from a terminal: openssl s_client -connect yourdomain.com:443 -servername yourdomain.com. Look at the returned certificate dates and chain. If it still shows the old certificate, the renewal likely did not apply to this host. For a controlled diagnosis of **nginx proxy manager certificate renewal**, clear the browser cache or test in a private window before assuming failure. If the certificate is correct but trust still fails, check that the system time on the NPM container is accurate. As a rollback, reselect the previous certificate in the proxy host settings and save; this restores the prior state while you investigate. If these checks do not resolve it, [ask for help](/#consult).

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")
