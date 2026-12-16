# VibePay for Grok Build

Agent skill and MCP server for VibePay: set up bKash, Nagad, Rocket and Upay payment verification for a website, add wallet numbers and a phone, and run test...

## Installation

In Grok Build open `/plugin`, search for VibePay, and install. Then set your own key in the environment that starts Grok Build:

```
export VIBEPAY_MCP_TOKEN=<your key, starts with vpm_>
```

Get the key from https://payment.vibetool.org/panel/developers. Nothing is bundled in this plugin.

## Components and permissions

One HTTP MCP connection and one skill. No scripts, hooks, local executables or dependency installs.

## Network and credentials

- `https://payment.vibetool.org/mcp`: hosted MCP server (Streamable HTTP).
- The plugin reads one environment variable, `VIBEPAY_MCP_TOKEN`, and sends it only as the `Authorization: Bearer` header to `payment.vibetool.org`. It reads nothing else.
- Tools act only on the account that owns the key and are limited by that account's plan.

## Ownership and license

Maintained by VibeTool (https://vibetool.org). MIT licensed. Use of the hosted service is governed by the terms at https://app.vibetool.org/terms and the privacy policy at https://app.vibetool.org/privacy.
