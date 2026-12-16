# Troubleshooting

Start with the data, then the cause. MCP tools in brackets.

## A payment stays PENDING or INITIATED

1. `get_payment {invoice_id}`: read the events. `INITIATED` means the customer never entered a TrxID; `PENDING` means a TrxID was entered and no matching SMS has arrived or it needs review.
2. Is the phone online? `list_devices`: `online`, `battery`, `last_seen_at`. If offline: open the VibePay app, check internet, SMS permission and battery optimisation, keep the phone on.
3. Did the SMS arrive and parse? `list_sms`: look for the amount and `parse_status`. If `unparsed`, take a real SMS from the owner and run `test_sms_parser`; a new SMS format needs a parser rule (admin or support).
4. Why it does not match: wrong TrxID typed; paid less than the charge (with `match_mode: exact`, any difference); the SMS is older than `trx_window_min`; the TrxID or SMS was already used; the customer paid a different wallet number (check `list_wallets` and which brand each serves); `balance_check: strict` flagged the SMS.
5. The owner can review and approve a pending payment in the panel (Payments). An agent cannot.

## SMS arrives but the sender is not recognised

Wallet SMS must come from the provider's own sender name (for example `bKash`, `NAGAD`, `16216`). Texts from a normal phone number are ignored on purpose, so a customer cannot fake a payment by texting the merchant phone.

## Webhook not arriving

`list_webhook_deliveries`: look at `http_status`, `error`, `attempts`. Then:
- No deliveries at all: no webhook URL on the brand or the payment (`get_brand`), or the plan does not include webhooks (`get_account`).
- `error` mentions a private or reserved address: the URL must be reachable from the internet, not `localhost` or a private IP. Use a tunnel while developing.
- `401` or `403` from your server: your handler rejects the request. Check the signature code uses the RAW body and the right secret (`whsec_...` of this brand).
- `5xx` or timeout: answer within 10 seconds and do the work after replying.
- `send_test_webhook` reproduces it without making a payment.

## API call returns an error

See the table in `api-and-webhooks.md`. Most common: `invalid_api_key` (regenerated key, or LIVE key used against test data), `domain_not_allowed` (add the domain with `update_brand` `extra_domains`), `merchant_inactive` (plan ended: Billing), `quota_exceeded` (monthly limit), `rate_limited` (back off 60 seconds).

## MCP problems

- 401 on a tool call: token wrong, revoked, or the account is not active. Make a new token.
- "does not have the setup permission": make a new token with it ticked; permissions cannot be added later.
- Tools list is empty in the client: the URL must end in `/mcp` and the client must support remote HTTP servers. Test with curl (`tools/list` needs no token).
- Plan limit when adding a brand, wallet or phone: `get_account`; the owner upgrades or removes one in the panel.

## Test payment works, live payment does not

Live needs: an active plan, a LIVE key in production, an active wallet number serving the brand, an online phone with SMS permission, and a real payment to that exact number. Run `get_setup_status`: its `next_steps` name the gap.
