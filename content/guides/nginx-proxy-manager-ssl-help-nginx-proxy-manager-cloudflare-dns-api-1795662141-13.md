---
title: "Cloudflare DNS API Fails TXT Validation in Nginx Proxy Manager"
description: "Certificate issuance stalls at DNS validation because Cloudflare rejects the TXT record. Check API token scope, zone permissions, and propagation with these steps."
seo_title: "Cloudflare DNS API Fails TXT Validation in Nginx Proxy Manager"
seo_description: "Certificate issuance stalls at DNS validation because Cloudflare rejects the TXT record. Check API token scope, zone permissions, and propagation with these steps."
keywords:
  - "nginx proxy manager cloudflare dns api"
date: 2026-12-05T11:02:02+08:00
publishDate: 2026-12-05T11:02:02+08:00
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

You are issuing a certificate in Nginx Proxy Manager and the DNS challenge stops because Cloudflare never accepts the TXT record.

## Confirm the API token and zone scope

Open your Cloudflare API token settings. The token must have Zone:DNS:Edit and Zone:Zone:Read for the specific zone, not just global read. If the token is scoped to All zones but the domain sits under a different account, validation will fail silently. Regenerate the token with the exact zone selected, then paste it into the **nginx proxy manager cloudflare dns api** credential field and save.

## Check the TXT record path

In Nginx Proxy Manager, the DNS provider should be Cloudflare and the credentials should match the token above. Trigger the certificate again and watch the challenge. If it still stops, query the record directly:

dig TXT _acme-challenge.yourdomain.com @1.1.1.1 +short

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

A correct result returns the TXT value within 30 seconds. No answer means Cloudflare did not create the record, so the token lacks DNS edit rights or the zone ID is wrong. An answer with a stale value means an old challenge record is blocking the new one; delete the _acme-challenge TXT record in Cloudflare and retry.

## Verification test

After fixing the token, request the certificate once more. Success shows the DNS challenge completing and the certificate saved. Then run the dig command again; the TXT value should match the new challenge and disappear after issuance.

## Rollback and recovery

If you changed the token and issuance still fails, restore the previous token and remove any partial _acme-challenge records before retrying. For persistent account-level issues, [ask for help](/#consult).
