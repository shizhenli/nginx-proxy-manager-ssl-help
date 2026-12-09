---
title: "DNS Challenge Rejected: Why Your TXT Record Never Reaches the Provider"
description: "Troubleshoot nginx proxy manager dns challenge failed when the DNS provider rejects the TXT record. Check credentials, permissions, and propagation with exact steps."
seo_title: "DNS Challenge Rejected: Why Your TXT Record Never Reaches the Provider"
seo_description: "Troubleshoot nginx proxy manager dns challenge failed when the DNS provider rejects the TXT record. Check credentials, permissions, and propagation with exact steps."
keywords:
  - "nginx proxy manager dns challenge failed"
date: 2026-12-09T11:02:05+08:00
publishDate: 2026-12-09T11:02:05+08:00
draft: false
categories:
  - "Reverse Proxy & SSL"
category_slug: "reverse-proxy-ssl"
---

You are issuing a certificate in Nginx Proxy Manager, but the process stops at DNS validation because your DNS provider never accepts the TXT record.

## Check the DNS Provider Credentials

Open your DNS provider's API settings and confirm the credentials NPM uses. A common cause is using an API key with read-only permissions. The provider must allow record creation and deletion. Verify the key is active and not expired. If you recently rotated keys, update them in NPM under SSL Certificates > your certificate > Edit. After saving, retry issuance. If the log still shows an authentication error, the key is wrong or lacks zone-level write access.

## Confirm the Correct Zone and Record Name

In the NPM log, find the exact TXT record name it tries to create, such as _acme-challenge.example.com. Check that your DNS provider hosts the zone example.com, not a subdomain. If the zone is different, the API call targets a non-existent zone and silently fails. Also ensure no existing TXT record with the same name blocks creation. Delete stale _acme-challenge records manually, then retry.

## Verify Propagation Before Retrying

After a failed attempt, use a public DNS lookup tool to query the TXT record name. If no record appears, the provider rejected the API call. If a record appears but issuance still fails, wait five minutes and retry. This is your verification test: the TXT value must match the one in the NPM log. A mismatch means the provider cached an old value.

## Rollback and Recovery

If you changed credentials or deleted records, restore the previous API key or re-add any removed TXT records. Then restart the NPM container to clear cached state. If the **nginx proxy manager dns challenge failed** persists after these checks, the provider's API may be rate-limiting or blocking your server's IP.

![A laptop displaying proxy host settings and a browser HTTPS test](/images/service-detail-960.webp "Nginx Proxy Manager host and certificate verification")

[Ask for help](/#consult) with the exact log line for further diagnosis.
