# REST API and webhooks

Base URL `https://payment.vibetool.org/api/v1`. JSON in and out. Header `X-API-KEY: <brand key>` (also `Authorization: Bearer <key>`). The key picks the brand and the mode: `vpt_` = test, `vpl_` = live. Limit: 300 requests a minute per key. Dates are `YYYY-MM-DD HH:MM:SS` in Bangladesh time (UTC+6). Amounts are strings with two decimals in BDT.

| Method and path | Use |
|---|---|
| `POST /checkout` | Create a payment, returns `payment_url` |
| `POST /verify` `{invoice_id}` or `GET /payments/{invoice_id}` | Current state of a payment |
| `GET /payments?status=&from=&to=&page=&per_page=` | List (newest first, per_page up to 100) |
| `POST /refund` `{invoice_id\|transaction_id, reason}` | Mark a COMPLETED payment as REFUNDED (the money is sent back by hand) |
| `GET /methods?amount=` | Payment methods on the checkout |
| `GET /ping` | Check the key; returns brand and mode |

## Create a payment

`POST /checkout` body: `amount` (required), `redirect_url` (required, on a brand domain; `invoice_id` is appended), `cancel_url`, `full_name`, `email`, `phone`, `metadata` (object up to 8 KB, returned unchanged), `webhook_url` (overrides the brand's), `return_type` (`GET` default or `POST`), `currency` (`BDT` or `USD`), `description`.

Response: `{status:true, message, payment_url, invoice_id, amount, currency, expires_at, mode}`. Redirect the customer to `payment_url`.

## Verify

Response fields: `status`, `invoice_id`, `amount`, `fee`, `charged_amount`, `paid_amount`, `payment_method` (`bkash`, `nagad`, `rocket`, `upay`, `manual`...), `sender_number`, `transaction_id`, `metadata`, `mode`, `date`, `payment_url`. Only `COMPLETED` means paid. Before fulfilling an order check: status COMPLETED, `metadata` matches the order, `paid_amount` or `amount` is enough, the `transaction_id` is not already used for another order, `mode` is `live` in production.

## Statuses

`INITIATED` created. `PENDING` TrxID submitted, waiting for the SMS or a review. `COMPLETED` paid (can later become REFUNDED). `CANCELLED`. `EXPIRED`. `REFUNDED`.

## Errors

Body: `{status:false, message, code}`.

| HTTP | code | Meaning |
|---|---|---|
| 401 | `unauthenticated`, `invalid_api_key` | No key, or wrong / regenerated key |
| 403 | `brand_disabled`, `merchant_inactive`, `domain_not_allowed` | Brand off; no active plan or suspended; URL not on a brand domain |
| 404 | `not_found` | No such payment for this key |
| 409 | `invalid_state` | E.g. refunding an unpaid payment |
| 422 | `invalid_amount`, `invalid_url`, `invalid_email`, `invalid_currency`, `no_exchange_rate`, `invalid_metadata`, `validation_error` | Bad input |
| 429 | `quota_exceeded`, `rate_limited` | Plan's monthly payment limit; too many requests |

## Webhooks

Set the brand's webhook URL (or pass `webhook_url` per payment). VibePay sends `POST` JSON with headers `X-VibePay-Event` and `X-VibePay-Signature: sha256=<hex>`. Body: `event` (`payment.completed`, `payment.pending`, `payment.refunded`, or `webhook.test`) plus the same fields as verify. The signature is the HMAC-SHA256 of the **raw body** with the brand's webhook secret (`whsec_...`). Compare in constant time.

Respond with any 2xx within 10 seconds. Failed deliveries are retried after 1 min, 5 min, 15 min, 1 hour and 6 hours, so the same event can arrive more than once: make the handler idempotent (key on `invoice_id` + `event`). Every attempt is in the webhook log (panel: Webhooks, with Resend).

```php
$raw = file_get_contents('php://input');
$expected = 'sha256=' . hash_hmac('sha256', $raw, getenv('VIBEPAY_WEBHOOK_SECRET'));
if (!hash_equals($expected, $_SERVER['HTTP_X_VIBEPAY_SIGNATURE'] ?? '')) { http_response_code(401); exit; }
```

## UddoktaPay compatibility

`POST /api/checkout-v2`, `/api/verify-payment`, `/api/refund-payment` accept UddoktaPay bodies and the `RT-UDDOKTAPAY-API-KEY` header, so an existing UddoktaPay module works by changing the base URL and key only. Webhooks for those payments use the UddoktaPay body shape.

## Test mode

A TEST key's payments show a TEST MODE bar, have Simulate success / failure buttons (no phone needed), still redirect and send webhooks, return `"mode":"test"` and do not count against the plan.
