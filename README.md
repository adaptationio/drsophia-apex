# drsophia-apex

Tiny GitHub Pages site that serves the apex `drsophia.ai` (without www) with a valid Let's Encrypt cert and immediately redirects to `https://www.drsophia.ai/`.

## Why

Apex `drsophia.ai` previously had an A record pointing at a dead Wix IP (`185.230.63.107`) with no valid TLS cert (Let's Encrypt expired 14 Jan 2026). Visitors typing `drsophia.ai` without the `www` hit a security warning.

GitHub Pages stable apex IPs are configured on Hostinger:

```
185.199.108.153
185.199.109.153
185.199.110.153
185.199.111.153
```

This repo's `CNAME` file binds `drsophia.ai` (apex) as the custom domain → GitHub Pages auto-issues a Let's Encrypt cert → redirects all apex traffic to `www.drsophia.ai`.

Created 20 May 2026 as an interim fix while Vlad's Cloudflare DNS migration is queued. Once Cloudflare DNS migration completes, this repo can be removed.

## Files

- `index.html` — 3-layer redirect (JS `location.replace` preserves path/query/hash, `<meta http-equiv="refresh">` fallback, visible link fallback)
- `CNAME` — binds `drsophia.ai` apex to this Pages site
