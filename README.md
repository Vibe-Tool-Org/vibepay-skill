# VibePay: agent skill and MCP server
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-vibe-tool-org-vibepay-skill-dc506880/badge.svg)](https://www.tensorblock.co/mcp/servers/github-vibe-tool-org-vibepay-skill-dc506880)


[![M8ven Score](https://m8ven.ai/badge/mcp/vibe-tool-org/vibepay-skill)](https://m8ven.ai/mcp/vibe-tool-org/vibepay-skill?s=readme)

[VibePay](https://payment.vibetool.org) confirms bKash, Nagad, Rocket and Upay payments for websites in Bangladesh. The customer pays to the merchant's own wallet number, an Android phone forwards the wallet SMS, and VibePay matches the transaction id and amount and confirms the order in seconds. VibePay never holds the money.

This repository holds what an AI agent needs to set it up and test it:

- **`skills/vibepay`**: an [Agent Skill](https://agentskills.io) (`SKILL.md` plus references). It teaches an agent the order of a VibePay setup, how the API and signed webhooks work, checkout code for PHP, Laravel, Node.js, Python and WordPress, how to debug a payment that stays pending, and the safety rules (never invent a wallet number, never expose a key).
- **`.mcp.json` / `server.json`**: the connection details for the **MCP server** at `https://payment.vibetool.org/mcp`, which lets the agent read your account, add a brand and wallet numbers, pair a phone, get the test API key and run test payments.

You need a VibePay account with a plan (or trial). Make a token in the panel: **Developers & API**, then **AI agents (MCP)**, then **Create token**. It starts with `vpm_` and is shown once.

## Install the skill

Any agent that supports Agent Skills:

```bash
npx skills add https://payment.vibetool.org --skill vibepay
```

or from this repository:

```bash
npx skills add Vibe-Tool-Org/vibepay-skill --skill vibepay
```

Or copy `skills/vibepay/` into your agent's skills folder (Claude Code: `~/.claude/skills/vibepay/`, or `.claude/skills/vibepay/` in a project).

As a Claude Code plugin (skill and MCP server together):

```
/plugin marketplace add Vibe-Tool-Org/vibepay-skill
/plugin install vibepay@vibepay
```

Claude Code asks for your token when you enable the plugin and keeps it as a secret setting.

## Connect the MCP server

Claude Code:

```bash
claude mcp add --transport http vibepay https://payment.vibetool.org/mcp \
  --header "Authorization: Bearer $VIBEPAY_TOKEN"
```

Cursor, VS Code and Codex: https://payment.vibetool.org/docs/mcp

## What the agent can do

Read: `get_setup_status`, `get_account`, `list_providers`, `list_brands`, `get_brand`, `list_wallets`, `list_devices`, `list_payments`, `get_payment`, `list_sms` (summary only), `list_webhook_deliveries`, `test_sms_parser`.

Test (token permission `test`): `create_test_payment`, `simulate_payment`, `send_test_webhook`. Test mode only, no real money.

Setup (permission `setup`): `create_brand`, `update_brand`, `get_api_keys` (test key), `create_wallet`, `update_wallet`, `set_wallet_status`, `start_device_pairing`. The live API key and webhook secret need the extra `keys` permission.

Plus four documentation resources and three prompts (`setup_gateway`, `integrate_checkout`, `debug_payment`).

## What it can never do

It cannot refund, approve, cancel or delete a payment, rotate a key, or change your profile, billing or password. It never sees SMS text or sender numbers. Every wallet change and every live-key reveal is written to your activity log and emailed to you. Revoke a token in the panel and the agent is signed out at once. Use a separate token per agent and leave the `keys` permission off unless you need it.

## Where the files are served from

The same skill is published by the site for installers that read the Agent Skills discovery file:
`https://payment.vibetool.org/.well-known/agent-skills/index.json`

## License

MIT. See `LICENSE`.

## Antigravity and Grok Build

This repository is also an Antigravity plugin (`plugin.json` and `mcp_config.json` at the root) and a Grok Build plugin (the `grok/` folder, which reads your key from an environment variable).

Clone it into `~/.gemini/config/plugins/` (or `.agents/plugins/` inside a workspace), or install it from a local folder with `agy plugin install ./folder`.

Antigravity asks for your own key when you enable the plugin and stores it locally.
