# PaymentAttempts Google Sheet

The integration creates a tab named **PaymentAttempts** in the same spreadsheet used by the existing `Order` tab if it does not exist, then writes the header row automatically when the tab is empty.

Columns A:V:

1. created_at
2. updated_at
3. eg_order_id
4. attempt_id
5. cashfree_request_order_id (merchant-supplied Cashfree `order_id`)
6. cf_order_id (Cashfree-generated order reference)
7. cf_payment_id (Cashfree-generated transaction reference)
8. group
9. customer_name
10. phone
11. address
12. notes
13. items_json (server-priced order snapshot)
14. items_text (legacy Order sheet line-item format)
15. expected_amount
16. currency
17. payment_status
18. order_status
19. notification_status
20. notification_error
21. persisted_at
22. cf_payment_ids_json (all transaction IDs returned by Cashfree for the order)

Do not rename or reorder these columns after deployment.

## Important Google Sheets limitation

Google Sheets does not provide a unique constraint or compare-and-set transaction for an order ID. The implementation checks `Order!B:B` before append and serializes writes within one running server process. This prevents ordinary webhook retries from duplicating an order, but it cannot provide a mathematically strict cross-instance idempotency guarantee when multiple serverless instances execute simultaneously. A strict guarantee would require a transactional/unique-key store or a single serialized writer. This implementation intentionally does not add a database.

Status values:

- `payment_status`: `PENDING`, `SUCCESS`, `FAILED`
- `order_status`: `PAYMENT_PENDING`, `CONFIRMED`, `PERSISTED`
- `notification_status`: `PENDING`, `ACCEPTED`, `FAILED`, `NOT_CONFIGURED`

A failed payment attempt leaves the overall order at `PAYMENT_PENDING`; it does not close the Exotic Grove order. While the Cashfree order remains `ACTIVE`, a retry reuses its payment session. A new PaymentAttempts row with the same EG Order ID and a new merchant-supplied Cashfree order ID is created only after the previous Cashfree order expires/terminates or Cashfree order creation had failed.
