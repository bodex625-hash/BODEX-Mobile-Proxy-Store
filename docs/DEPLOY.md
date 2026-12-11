# Deployment checklist

This repository is independent. Create a NEW Cloudflare D1 database and NEW Worker/Pages projects. Never reuse a previous BODEX database, Worker, secret or environment.

1. Create D1 database named bodex-mobile-store.
2. Replace database_id in wrangler.toml with the new D1 ID.
3. Apply schema: wrangler d1 execute bodex-mobile-store --remote --file=db/schema.sql
4. Add secrets: wrangler secret put HPROXY_API_KEY and wrangler secret put BODEX_ADMIN_TOKEN.
5. Set PUBLIC_ORIGIN to the exact Pages origin; keep SALES_ENABLED=false.
6. Deploy Worker: wrangler deploy.
7. Deploy public/ as a separate Pages project. Set API_BASE in public/app.js to the Worker origin if Pages and Worker are not wired together.
8. Test registration, login, ledger, payment review, catalog, and quotes before any purchase.
9. Verify a live HProxy mobile product is family=mobile, shape=gateway_gb, delivery=lines. Mobile GB packages are generated through POST /plans/{id}/generate, not /proxies.
10. Only after provider fulfillment mapping, customer-to-plan isolation, SOCKS5 TCP tests, and payment verification pass, implement customer plan-line generation and deliberately enable sales.

HProxy order semantics: gateway GB order body contains product_id, quantity and optional expected_amount_cents; no country or carrier fulfillment_meta. Generate SOCKS5 with protocol=socks5; leave udp unset/false. Never expose HProxy credentials in client code.

NOWPayments is not integrated. Sham Cash intents are pending until admin review. No automatic deposit credit occurs from customer submission.

## Admin plan attachment (manual reconciliation)

The owner API and the storefront use one provider wallet. After a provider order is completed, verify the matching new Mobile plan in the HProxy dashboard or with `GET /api/v1/plans?status=all`. Never guess a plan ID or attach a plan based only on product family. Check that the provider plan belongs to the just-fulfilled order and has the expected Mobile product and GB balance.

Then call the Worker admin endpoint from a trusted admin device/server (never from public browser JavaScript):

```bash
curl -X POST "https://YOUR-WORKER/api/admin/orders/attach-plan" \
  -H "Content-Type: application/json" \
  -H "X-Admin-Token: YOUR_BODEX_ADMIN_TOKEN" \
  -d '{"order_id":"BODEX_ORDER_UUID","plan_id":"HPROXY_PLAN_ID"}'
```

The Worker checks the provider plan's product and active state, labels it with the BODEX order ID, and links it to that customer order. Once linked, the customer account displays SOCKS5 generation controls. Generation uses `protocol=socks5`; the request deliberately omits the `udp` option. HProxy validates the requested country against its live pool.

This manual step is intentionally required until an authenticated and verified provider fulfillment webhook/polling flow is implemented and tested. Do not enable sales for unattended production until that is complete.
