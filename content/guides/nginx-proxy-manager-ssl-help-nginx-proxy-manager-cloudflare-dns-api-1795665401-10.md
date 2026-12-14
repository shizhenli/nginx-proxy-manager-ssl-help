---
title: "Cloudflare DNS API: Fix TXT Record Rejection in Nginx Proxy Manager"
description: "Certificate issuance stalls at DNS validation because Cloudflare rejects the TXT record. Fix the API token permissions and zone settings in Nginx Proxy Manager."
seo_title: "Nginx Proxy Manager Cloudflare DNS API: TXT Record Rejected at Validation"
seo_description: "Certificate issuance stalls at DNS validation because Cloudflare rejects the TXT record. Fix the API token permissions and zone settings in Nginx Proxy Manager."
keywords:
  - "nginx proxy manager cloudflare dns api"
date: 2026-12-14T09:02:18+08:00
publishDate: 2026-12-14T09:02:18+08:00
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

You are issuing a certificate in Nginx Proxy Manager and the DNS challenge stops because Cloudflare never accepts the TXT record.

## Check the API token scope first

Open your Cloudflare API token settings. The token must have Zone:DNS:Edit and Zone:Zone:Read permissions for the specific zone. A token limited to a different zone, or missing DNS:Edit, will silently fail to create the TXT record. After saving, re-enter the token in NPM's DNS provider credentials and retry. If NPM logs show "unauthorized" or "invalid token," the token is the problem, not the DNS propagation.

## Verify the zone and record visibility

Confirm the domain in NPM matches the Cloudflare zone exactly, including subdomain delegation. Then, during the next attempt, watch the Cloudflare DNS dashboard for a _acme-challenge TXT record. If it never appears, the API call is being rejected before creation. If it appears but NPM still fails, check that the record is not proxied (grey cloud) and that no conflicting CNAME exists at _acme-challenge.

## Run a direct verification test

From the NPM host, query the record manually:

dig TXT _acme-challenge.yourdomain.com @1.1.1.1 +short

An empty answer means Cloudflare did not publish the record. A returned value means publication worked and the failure is elsewhere. Repeat after 60 seconds to rule out propagation delay.

## Rollback and recovery

If you changed token permissions or zone settings and issuance still fails, revert to the previous token and remove any stale _acme-challenge records before retrying. Keep a copy of the working token so you can restore it quickly. For persistent API rejection with a valid token, consult

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

[Ask for help](/#consult).

A correctly scoped **nginx proxy manager cloudflare dns api** token resolves most TXT rejections at this step.
