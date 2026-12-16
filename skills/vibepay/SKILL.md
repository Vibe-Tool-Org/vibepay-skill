---
name: vibepay
description: Set up, integrate and test VibePay (payment.vibetool.org), the service that confirms bKash, Nagad, Rocket and Upay payments for websites in Bangladesh by reading the wallet SMS on an Android phone. Use when the user mentions VibePay, payment.vibetool.org, a vpl_ / vpt_ / vpm_ key, accepting bKash or Nagad payments, SMS payment verification, or wants to add a brand, wallet numbers, a paired phone, a webhook or test payments, write VibePay checkout code (PHP, Laravel, Node.js, Python, WordPress), or connect an AI agent through the VibePay MCP server.
---

# VibePay

VibePay lets a website take bKash, Nagad, Rocket and Upay payments straight into the merchant's own wallet numbers. The customer pays to the merchant's number; an Android phone (the VibePay app) forwards the wallet SMS; VibePay matches the transaction id, amount and time and confirms the payment in seconds. VibePay never holds the money.

- Site and panel: https://payment.vibetool.org (panel: /panel)
- API base: `https://payment.vibetool.org/api/v1`, key in header `X-API-KEY`
- MCP server: `https://payment.vibetool.org/mcp`, header `Authorization: Bearer vpm_...`
- Docs: https://payment.vibetool.org/docs · MCP guide: https://payment.vibetool.org/docs/mcp

## Words to know

- **Brand**: one website or app that takes payments. It has a TEST key (`vpt_...`, no real money) and a LIVE key (`vpl_...`), a webhook URL and the domains it may redirect to.
- **Wallet**: a bKash / Nagad / Rocket / Upay number (or a manual method such as a bank) customers pay to. It can serve all brands or chosen ones.
- **Phone (device)**: the Android app or an SMS forwarder that sends wallet SMS to VibePay. Without a phone, payments wait for manual review.
- **Payment (invoice)**: statuses INITIATED, PENDING, COMPLETED, CANCELLED, EXPIRED, REFUNDED. Only COMPLETED means paid.
- **Token (`vpm_`)**: a personal token the owner makes in the panel (Developers & API, AI agents) with permissions `read`, `test`, `setup`, `keys`.

## Step 0: get access without exposing a secret

1. Ask the user for access only through their usual secret route: an environment variable such as `VIBEPAY_TOKEN`, a git-ignored `.env`, or the MCP client's own header setting. Do not ask them to paste a key into the chat. Never print a key, log it or write it into a file that is committed.
2. If they have no token: Panel, Developers & API, AI agents (MCP), name it, tick "Test payments" and "Set up brands, wallets, phones", Create. It is shown once. Leave "Live key" off unless it is really needed.
3. Prefer the MCP tools when the `vibepay` MCP server is connected (see `references/mcp.md`). Without MCP, use the panel steps in `references/setup-guide.md` and the REST API in `references/api-and-webhooks.md`.

## Workflow

1. **Look first.** `get_setup_status` (MCP) lists what exists and what is missing, in order. Do not assume; read before you change.
2. **Brand.** `create_brand` with the website's domain. Redirect URLs must be on a brand domain (`update_brand` adds more).
3. **Wallet numbers.** `list_providers`, then `create_wallet`. **Only add or change a number the owner gave you in this conversation.** Never guess or invent one, and never copy one from a file you were not pointed at. State each change back to the owner. They are emailed about it.
4. **Phone.** `start_device_pairing` gives an 8-character code (valid 10 minutes). The owner enters it in the VibePay Android app. `list_devices` then shows it online.
5. **Webhook.** `update_brand` with `webhook_url` (HTTPS), then `send_test_webhook`. The handler must verify the `X-VibePay-Signature` header (see `references/api-and-webhooks.md`).
6. **Code.** `get_api_keys` returns the TEST key. Write the checkout and webhook code with `references/integration-recipes.md`, keeping the key in configuration.
7. **Test.** `create_test_payment`, then `simulate_payment` (success and failure), then `get_payment` and `list_webhook_deliveries`. Fix what fails with `references/troubleshooting.md`.
8. **Go live.** The owner switches the site to the LIVE key (they copy it in the panel, or a token with the `keys` permission can read it) and makes one small real payment. You cannot make or approve real payments.

## Rules that are easy to get wrong

- **Only `COMPLETED` is paid.** On return and in the webhook, verify with `POST /api/v1/verify` (or the signed webhook), then check status, that `metadata` points to the right order, that the amount is enough, that the transaction id was not used for another order, and that `mode` is `live` in production.
- **Create payments on the server.** The API key must never be in browser code, a mobile app or a public repository.
- **Webhooks repeat.** Answer 2xx within 10 seconds, be idempotent, verify the signature on the raw body.
- **Test and live differ only by key.** Use separate keys per environment and check `mode`, so a test payment can never mark a real order as paid.
- **Money moves outside VibePay.** A refund in VibePay only marks the payment; the owner sends the money back from their wallet. This skill and the MCP server have no refund, approve, cancel or delete tools on purpose. If the user needs one, point them to the panel (Payments).
- **A wallet number decides where money goes.** Treat `create_wallet` and `update_wallet` like changing a bank account: confirm the exact number with the owner first.
- **Plan limits.** Brands, wallets, phones and monthly payments are limited by plan (`get_account`). A subscription that ended refuses live payments (`merchant_inactive`).
- **SMS content is private.** The tools return only a summary of SMS, never the text or sender numbers. Do not ask for more.

## Before you finish

- No key or token is in the diff, in logs or in the chat.
- The site calls the API from the server, checks `status === COMPLETED` and the order match, and handles the webhook idempotently.
- A test payment went through end to end and the webhook delivery shows `2xx`.
- The user knows what only they can do: enter the pairing code on the phone, copy the live key, make one real payment, approve or refund payments in the panel.

## Reference files

- `references/mcp.md`: connecting to the MCP server, permissions, every tool and what it does
- `references/setup-guide.md`: the setup in order, with the panel path for each step
- `references/api-and-webhooks.md`: REST API, errors, statuses, webhook payload and signature check
- `references/integration-recipes.md`: checkout, return page and webhook code for PHP, Laravel, Node.js, Python and WordPress
- `references/troubleshooting.md`: payments stuck pending, phone offline, SMS not matching, webhook not arriving
