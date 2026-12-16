# VibePay MCP server

Endpoint: `https://payment.vibetool.org/mcp` (plain HTTP POST, JSON-RPC 2.0, no sessions). Protocol versions 2026-07-28 and 2024-11-05 to 2025-11-25. Listing tools, resources and prompts needs no login; calling a tool needs a bearer credential.

## Credentials

| Credential | Looks like | What it can do |
|---|---|---|
| Account token | `vpm_` + 40 characters | Permissions chosen by the owner when making it: `read` (always), `test`, `setup`, `keys` |
| Brand TEST key | `vpt_...` | Read that brand, and run the test tools for that brand |
| Brand LIVE key | `vpl_...` | Read that brand only |

The owner makes tokens in the panel: Developers & API, AI agents (MCP). The token is shown once; only its hash is stored; it can be revoked at any time. `keys` only works together with `setup`. A permission cannot be added later: make a new token.

Send it as `Authorization: Bearer <credential>` (or `X-API-KEY`).

## Connect

```bash
# Claude Code
claude mcp add --transport http vibepay https://payment.vibetool.org/mcp --header "Authorization: Bearer $VIBEPAY_TOKEN"
```

Cursor (`~/.cursor/mcp.json`): `{"mcpServers":{"vibepay":{"url":"https://payment.vibetool.org/mcp","headers":{"Authorization":"Bearer ${env:VIBEPAY_TOKEN}"}}}}`

Codex (`~/.codex/config.toml`): `[mcp_servers.vibepay]` with `url = "https://payment.vibetool.org/mcp"` and `bearer_token_env_var = "VIBEPAY_TOKEN"`.

The Claude Code plugin (`/plugin marketplace add Vibe-Tool-Org/vibepay-skill`, then `/plugin install vibepay@vibepay`) installs this skill and the connection together and asks for the token once.

## Tools

Read (always allowed): `get_setup_status`, `get_account`, `list_providers`, `list_brands`, `get_brand`, `list_wallets`, `list_devices`, `list_payments`, `get_payment`, `list_sms`, `list_webhook_deliveries`, `test_sms_parser`.

Test (`test`): `create_test_payment`, `simulate_payment`, `send_test_webhook`.

Setup (`setup`): `create_brand`, `update_brand`, `get_api_keys`, `create_wallet`, `update_wallet`, `set_wallet_status`, `start_device_pairing`.

When a tool is refused for a missing permission the error says which one. Tell the owner to make a new token with it; do not try to work around it.

### What each tool needs and returns

- `get_setup_status {brand_id?}`: subscription, brands (webhook set? test and live payments completed), wallets, phones online, and `next_steps`, an ordered to-do list. Start here.
- `get_account {}`: plan, expiry, `limits` (null means unlimited), `usage`, `monthly_payments`.
- `list_providers {}`: `code` (`bkash`, `nagad`, `rocket`, `upay`, manual methods), `account_types`, `manual`.
- `list_brands {}`, `get_brand {brand_id?}`: ids, domains, webhook URL, settings, last 4 characters of keys. Never full keys. `brand_id` can be left out when the account has one brand or a brand key is used.
- `list_wallets {}`: id, provider, account type, number, label, fees, limits, status, brand ids.
- `list_devices {}`: id, name, model, online, battery, last seen, SMS today.
- `list_payments {brand_id?, mode?, status?, from?, to?, page?, per_page?}`, `get_payment {invoice_id}`: payment summary, `metadata`, events.
- `list_sms {parse_status?, limit?}`: summary only (provider, parse status, trx id, amount, whether used). No SMS text, no sender numbers.
- `list_webhook_deliveries {brand_id?, limit?}`: event, HTTP status your server answered, attempts, error.
- `test_sms_parser {sender?, text}`: how VibePay reads a wallet SMS. Saves nothing.
- `create_test_payment {brand_id?, amount, currency?, redirect_url?, full_name?, email?, metadata?}`: returns `invoice_id` and `payment_url`. `redirect_url` defaults to `https://<brand domain>/` and must be on a brand domain.
- `simulate_payment {invoice_id, outcome: success|failure}`: test-mode payments only. Fires the webhook.
- `send_test_webhook {brand_id?}`: sends `webhook.test` to the saved webhook URL; returns the HTTP status and the first 500 characters of the answer.
- `create_brand {name, domain, support_email?, webhook_url?}`: returns the TEST key. The live key and webhook secret are only included with the `keys` permission.
- `update_brand {brand_id?, name?, domain?, extra_domains?, support_email?, support_phone?, webhook_url?, invoice_expiry_min?, trx_window_min?, match_mode?, balance_check?, wallet_rotation?, customer_receipt?, usd_rate?}`: send only what changes. No status or key changes.
- `get_api_keys {brand_id?}`: TEST key and the API base. With `keys`: also the live key and webhook secret. Logged.
- `create_wallet {provider_code, account_type?, number, label?, instructions?, fee_fixed?, fee_percent?, min_amount?, max_amount?, daily_limit?, brand_ids?}`: Bangladesh mobile numbers look like `01XXXXXXXXX`. Manual methods need a `label`. Owner is emailed.
- `update_wallet {wallet_id, ...}`, `set_wallet_status {wallet_id, active}`: same fields. Changing a number redirects customer money: confirm first. Owner is emailed. Status only hides or shows a wallet.
- `start_device_pairing {}`: `code` (8 characters, 10 minutes), `uri` (`vibepay://pair?...`), steps for the phone.

## Resources and prompts

Resources: `vibepay://docs/overview`, `vibepay://docs/setup-guide`, `vibepay://docs/test-mode`, `vibepay://docs/statuses`.
Prompts: `setup_gateway {website}`, `integrate_checkout {framework}`, `debug_payment {problem}`.

## Tool errors

A failed tool returns `isError: true` with `{status:false, message, code?}`. Common ones: a missing permission, "No brand with that id" (use `list_brands`), a plan limit, `domain_not_allowed` (the redirect URL is not on a brand domain), invalid number or fee. Fix the input and call again; do not retry a limit or permission error.

HTTP-level: `401` with `WWW-Authenticate: Bearer` for a missing, wrong or revoked credential (or an inactive account); `429` after 300 calls a minute per account.

## What is not here, on purpose

No tool refunds, approves, cancels or deletes a payment, rotates a key, edits the profile, billing or password, or reads SMS text. The owner does these in the panel.
