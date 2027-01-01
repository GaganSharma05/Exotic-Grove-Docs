# Exotic Grove Cashfree integration (UAT patch)

## Flow

- Existing basket and customer form remain in place.
- `POST /api/order` validates the request, prices product IDs and quantities against the server-side JSON catalogue, creates an EG Order ID, records a PaymentAttempts row, then creates a Cashfree order.
- The browser opens Cashfree Hosted Checkout using the returned `payment_session_id` and server-selected mode.
- Cashfree posts to `/api/cashfree/webhook`; the server verifies the signature against the original raw request body.
- Webhook and server-side status reconciliation call the same `finalizeSuccessfulAttempt()` path, which calls the existing `saveOrder()` only after amount/currency/payment success checks.
- `GET /api/order?orderId=...` reconciles with Cashfree before returning status. It checks Get Payments for an Order and, when no payment attempt exists, Get Order to determine whether the Cashfree order has expired/terminated. An `ACTIVE` order remains pending so a retry cannot create a second payable order while the original may still complete. The return page polls every four seconds.
- A failed payment does not terminate the EG order. If Cashfree still reports the previous order as `ACTIVE`, a retry reuses that order's payment session. A new Cashfree order attempt under the same EG Order ID is created only after the previous Cashfree order expires/terminates or Cashfree order creation itself failed.

## IDs

- `eg_order_id`: Exotic Grove business order ID.
- `cashfree_request_order_id`: merchant-supplied Cashfree `order_id` for one attempt, used for Cashfree API lookups.
- `cf_order_id`: Cashfree-generated order reference.
- `cf_payment_id`: Cashfree-generated payment transaction reference.

## Catalogue pricing constraint

The UAT branch's admin editor stores overrides only in the browser's localStorage. The server cannot read those overrides and must never trust browser prices. Checkout therefore fetches the committed `public/groups/default.json` or `public/groups/mumbai.json` files from the same application origin as authoritative prices, with a 30-second server-side cache. The browser also sends its displayed total for a consistency check only; the server never uses it to calculate the charge. If the local display differs from the committed server catalogue, checkout is rejected and the customer must refresh. To publish a price change, update/deploy the relevant JSON catalogue. A future server-backed admin catalogue would be needed for live admin edits to affect checkout without deployment.

## Environment

Copy `.env.cashfree.example` into the deployment environment (do not commit a real `.env`). Configure `CASHFREE_ENV`, `CASHFREE_APP_ID`, `CASHFREE_SECRET_KEY`, `CASHFREE_API_VERSION`, and `APP_BASE_URL`. Keep `CASHFREE_ENV` identical for server-side API calls and browser checkout: the browser receives the mode from the server response, not a separate `VITE_` variable.

The existing Google credentials remain server-side: `GOOGLE_CLIENT_EMAIL`, `GOOGLE_PRIVATE_KEY`, `GOOGLE_PROJECT_ID`.

## Cashfree dashboard

Configure the webhook URL as:

`https://YOUR_HOST/api/cashfree/webhook`

Subscribe to payment success, payment failed and user-dropped events. The handler verifies `x-webhook-timestamp` and `x-webhook-signature` using the raw body.

## Customer notification

The former business-directed `wa.me` order handoff is removed. The patch includes a WhatsApp Cloud API template adapter that sends to the customer's phone after the order is persisted. It requires a valid Meta Cloud API token, phone-number ID, approved template name, language and Graph API version. Without those credentials/template, the order still persists and `notification_status` is marked `NOT_CONFIGURED` with a configuration message; no false claim of delivery is made. A successful Graph API response is recorded as `ACCEPTED` (accepted by WhatsApp for delivery), not as a confirmed handset delivery receipt. Once the notification environment is configured, a subsequent payment-status request can deliver the pending confirmation. Configure the template with three body parameters in this order: customer name, EG Order ID, order amount.

## Google Sheets idempotency caveat

`saveOrder()` retains the existing `Order!A:H` layout and checks column B for the EG Order ID before appending. The check is protected by a per-process lock. Google Sheets has no unique constraint/CAS operation, so this is best-effort across multiple serverless instances. The PaymentAttempts sheet is an audit/reconciliation ledger, not a transactional database.

## Local verification

1. Create the `PaymentAttempts` tab in the existing spreadsheet (or allow the code to create its header in an existing empty tab).
2. Configure sandbox credentials and the public HTTPS webhook URL for a deployed test environment. Localhost cannot receive Cashfree webhooks without a tunnel.
3. Run `pnpm install` only if the local checkout does not already have dependencies installed.
4. Run `pnpm generate-routes`, `pnpm check`, and `pnpm build`.
5. Test a successful payment, failed payment, dropped payment, duplicate success webhook, webhook delay/reconciliation, and retry after a confirmed failure.
6. Verify `Order!A:H` receives exactly one row with the EG Order ID only after success.

No source changes are applied to GitHub by this patch. Review and apply it locally.


## Repository credential hygiene

The reviewed UAT repository tree contains a file named `service-account.json`. This patch does not read or copy that file. Verify whether it contains a live Google service-account private key. If it does, revoke/rotate the key and remove the credential from repository history; adding it to `.gitignore` alone does not remove an already tracked secret. The integration uses the three Google credential environment variables instead.
