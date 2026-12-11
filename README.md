# BODEX Mobile Proxy Store

Standalone Cloudflare Pages + Worker + D1 storefront. This repository is independent of all prior BODEX projects.

## Product model

The integration discovers Mobile products from the owner's HProxy Standard API catalog and only exposes products with `family=mobile`, `shape=gateway_gb`, `delivery=lines`, and active state. Mobile GB is a gateway plan: the customer purchases a whole-number GB quantity, then generates SOCKS5 proxy lines from the plan. It is not a dedicated per-IP purchase.

HProxy documents Mobile as 4G/5G carrier proxies, billed per GB, with SOCKS5 support. The generation endpoint accepts `protocol: "socks5"`; UDP is not enabled by this storefront. Sticky duration is optional. The country is chosen when generating lines, not when ordering the GB plan. See official docs:
- [Products and pricing](https://hproxy.com/docs/proxy-api/products)
- [Orders](https://hproxy.com/docs/proxy-api/orders)
- [Plans and line generation](https://hproxy.com/docs/proxy-api/plans)
- [Webhooks](https://hproxy.com/docs/proxy-api/webhooks)

## Safety / launch state

- `SALES_ENABLED=false` by default.
- Owner Standard API only. No Reseller API or reseller approval requirement.
- HProxy API key is a Worker secret only: `HPROXY_API_KEY`.
- Customer passwords are PBKDF2-hashed; sessions are opaque bearer tokens stored as SHA-256 hashes.
- Wallet is an append-only D1 ledger. Customer payment requests cannot credit themselves.
- Sham Cash requires admin confirmation. NOWPayments is intentionally not integrated yet.
- Admin must manually verify and attach the newly fulfilled provider plan to the corresponding BODEX order. The customer can then generate SOCKS5 lines from that linked plan.
- The customer-facing endpoints scope orders and lines to the signed-in customer.
- The owner account's provider wallet pays HProxy. D1 records customer-level ownership and charges.

## Setup

See [docs/DEPLOY.md](docs/DEPLOY.md). Create a brand-new D1 database and Worker/Pages projects. Do not reuse old BODEX secrets, Workers, or D1 databases.

## Current limitations

This is the first deployable foundation, not a live production store. Do not enable sales until the full provider order/plan matching process, admin review, SOCKS5 TCP connection tests, payment reconciliation, rate limits, monitoring, and backups are verified. A provider order being submitted is not the same as the plan being linked and delivered.
