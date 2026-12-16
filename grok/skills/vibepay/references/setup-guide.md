# Setup guide: from a new account to the first live payment

Every step shows the MCP tool and the panel path (https://payment.vibetool.org/panel) for when MCP is not connected.

1. **Account and plan.** The owner registers and verifies their email, then picks a plan (a free trial may be offered). MCP: `get_account`. Panel: Billing. Without an active plan live payments are refused.
2. **Brand.** One brand per website or app. MCP: `create_brand`. Panel: Brands, Add brand. Fill in the domain (without `https://`), the support email and the webhook URL. The page then shows the TEST key and LIVE key.
3. **Wallet numbers.** MCP: `list_providers`, `create_wallet`. Panel: Wallets, Add wallet. Choose the provider, the account type that matches the real wallet (personal: the customer uses "Send Money"; agent: "Cash Out"; merchant: "Payment"), the number, optional fees (a percent or fixed amount added on top of the price) and limits, and which brands use it. If "wallet rotation" is on, numbers of the same wallet brand take turns, which spreads daily limits.
4. **Phone.** The phone that holds the wallet SIM runs the VibePay Android app (download on the Download page). MCP: `start_device_pairing`. Panel: Devices, Pair a phone. In the app, tap Scan QR and scan the code shown in the panel, or type the 8-character code (valid 10 minutes), allow the SMS permission and turn off battery optimisation for the app. The phone must stay on with internet. `list_devices` shows `online: true` within a minute. Instead of the app, another SMS forwarder app can be used: Devices, "Use another SMS forwarder app".
5. **Webhook.** MCP: `update_brand` with `webhook_url`; `send_test_webhook`. Panel: Brands, Webhook. Needs an HTTPS URL that answers 2xx within 10 seconds. The signing secret (`whsec_...`) is on the same page.
6. **Website code.** MCP: `get_api_keys` (TEST key). Panel: Developers & API. See `integration-recipes.md`. For WordPress / WooCommerce use the plugin from the Download page.
7. **Test payments.** MCP: `create_test_payment`, open `payment_url`, press "Simulate success" (or `simulate_payment`). Check the order was marked paid and the webhook arrived (`list_webhook_deliveries`; Panel: Webhook logs). Test payments do not count against the plan.
8. **Live.** Swap the TEST key for the LIVE key (Panel: Brands, API keys). Make one small real payment from another phone to the real wallet number, with the TrxID, and watch it turn COMPLETED. `get_setup_status` reports it when done.

## Settings worth knowing (`update_brand`)

- `invoice_expiry_min`: unpaid payments expire after this many minutes (default 30).
- `trx_window_min`: stops a customer reusing an older transaction; 15 minutes covers clock differences (default 15).
- `match_mode`: `min` accepts an equal or higher amount (recommended), `exact` accepts only the exact amount.
- `balance_check`: compares each SMS's wallet balance with the previous one to detect fake messages. `off`; `warn` flags a suspicious SMS but still auto-verifies; `strict` sends a suspicious SMS to manual approval.
- `wallet_rotation`: numbers of the same wallet brand take turns, which spreads daily limits.
- `customer_receipt`: email a receipt to the customer.
- `usd_rate`: Taka per US dollar, needed when the site sends `currency: "USD"`.
- `extra_domains`, plus redirect restriction: which domains `redirect_url` may use.

## Who does what

The agent can do steps 2, 3 (with the owner's numbers), 5, 6 and 7. Only the owner can: pay for a plan, hold the phone and enter the pairing code, copy the LIVE key into production, make the first real payment, and approve, cancel or refund payments.
