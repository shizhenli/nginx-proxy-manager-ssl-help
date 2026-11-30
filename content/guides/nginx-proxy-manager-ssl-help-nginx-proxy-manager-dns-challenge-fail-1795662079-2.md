---
title: "Nginx Proxy Manager DNS Challenge Failed: When the DNS Provider Rejects the TXT Record"
description: "Troubleshoot nginx proxy manager dns challenge failed at certificate issuance. Check API credentials, DNS propagation, and TXT record visibility, then verify and roll back safely."
seo_title: "Nginx Proxy Manager DNS Challenge Failed: Fix TXT Record Rejection"
seo_description: "Troubleshoot nginx proxy manager dns challenge failed at certificate issuance. Check API credentials, DNS propagation, and TXT record visibility, then verify and roll back safely."
keywords:
  - "nginx proxy manager dns challenge failed"
date: 2026-11-30T09:02:03+08:00
publishDate: 2026-11-30T09:02:03+08:00
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

You are issuing a certificate in Nginx Proxy Manager for a self-hosted service, and the process stops at DNS validation because your DNS provider never accepts the TXT record. This is a common **nginx proxy manager dns challenge failed** scenario, and it usually comes down to credentials, propagation, or record visibility.

## Check the DNS provider credentials first

Open the DNS provider settings in NPM and confirm the API token or key is still valid. A revoked or read-only token will let NPM create the challenge request but the provider will reject the TXT record write. Re-enter the credentials, save, and retry issuance. If the provider shows an authentication error in its audit log, that is your cause.

## Confirm the TXT record actually appears

After starting issuance, query the record directly from a terminal:

```
dig TXT _acme-challenge.yourdomain.com +short
```

Run it against your authoritative nameserver and against a public resolver. If the authoritative server returns nothing, NPM never wrote the record, so return to the credential check. If the authoritative server returns the value but the public resolver does not, you are waiting on propagation or a negative cache.

## Verification test

Wait for the TTL on the challenge record, then repeat the dig command until the value matches what NPM expects. Once the public resolver returns the correct TXT value, retry certificate issuance. A successful validation will move past the DNS step within a minute or two.

## Rollback and recovery

If you changed credentials or DNS settings and issuance still fails, restore the previous provider configuration and remove any stale _acme-challenge TXT records before retrying. Leaving old challenge records in place can cause repeated validation mismatches.

If the provider continues to reject writes after these checks,

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

[Ask for help](/#consult) with your provider name and the exact error from the issuance log.
