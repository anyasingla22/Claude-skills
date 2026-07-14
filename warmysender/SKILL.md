---
name: warmysender
description: Use when helping a user connect Claude to their WarmySender workspace, run cold email/warmup/LinkedIn/Instagram outreach tasks through it, or troubleshoot the WarmySender MCP integration — e.g. "install warmysender", "set up the WarmySender MCP server", "check my mailbox warmup status", "launch a cold email campaign from Claude".
---

# WarmySender

Reference skill for [WarmySender](https://warmysender.com), a cold email outreach and
deliverability SaaS platform (email warmup, cold email campaigns, LinkedIn and Instagram
outreach, multichannel sequences). This skill does **not** vendor WarmySender's product code —
it's a hosted SaaS, not a package. Use this skill to help the user connect Claude to their
WarmySender workspace via the official MCP server, and to work with it once connected.

## What the product does

- **Email warmup** — peer-to-peer network of real inboxes generates organic opens/replies and
  rescues mail from spam folders (Gmail, Outlook, Yahoo).
- **Cold email campaigns** — sequences with per-mailbox sending pacing.
- **LinkedIn & Instagram outreach** — automated connection/DM sequences alongside email.
- **Multichannel sequences** — mixes email, LinkedIn, and Instagram touches in one flow.
- **Prospect database** — built-in B2B contact database (hundreds of millions of verified
  contacts per their marketing pages).

Third-party product, not maintained by Anthropic — verify current behavior against
https://warmysender.com and https://warmysender.com/mcp before relying on details here.

## Installing the MCP server

WarmySender publishes an official launcher on npm: [`@warmysender/mcp`](https://www.npmjs.com/package/@warmysender/mcp).
It's a thin wrapper around `mcp-remote` that proxies to `https://warmysender.com/mcp`.

**You (Claude) cannot complete this installation on the user's behalf** — it needs either an API
key from their WarmySender account or an interactive browser OAuth consent. Walk the user through
it instead:

1. **Get credentials** — sign in at https://warmysender.com → **Settings → API Keys → Create new
   key**, and pick scopes (e.g. `campaigns:read`, `linkedin:read`, `warmup:write`). Or skip this
   and use OAuth (step 2b).
2a. **Register the server with an API key**:
    ```bash
    claude mcp add warmysender -- npx -y @warmysender/mcp --api-key=ws_YOUR_API_KEY
    ```
2b. **Or register it for OAuth** (omit `--api-key`; first connection opens a browser to
    warmysender.com for consent, and `mcp-remote` caches the resulting token):
    ```bash
    claude mcp add warmysender -- npx -y @warmysender/mcp
    ```
3. For Claude Desktop instead of Claude Code, add to `claude_desktop_config.json`:
   ```json
   {
     "mcpServers": {
       "warmysender": {
         "command": "npx",
         "args": ["-y", "@warmysender/mcp", "--api-key=ws_YOUR_API_KEY"]
       }
     }
   }
   ```
   Cursor, Windsurf, and Zed take the same `npx -y @warmysender/mcp --api-key=ws_...` command in
   their respective MCP config.

Relevant env vars: `WARMYSENDER_API_KEY` (alternative to `--api-key`), `WARMYSENDER_MCP_URL`
(override the endpoint — for self-hosted/staging).

Never ask the user to paste their raw API key into chat; have them pass it directly as a CLI
flag/env var or through the OAuth flow instead.

## What's available once connected

- 30+ tools spanning campaigns, warmup, LinkedIn, prospects, and suppressions.
- All actions route through the same schedulers as the WarmySender UI, so LinkedIn safety
  limits, warmup ramp-up, and per-mailbox send pacing are enforced identically to using the
  dashboard directly.
- By design there are **no** `delete_*`, direct-send, or account-connect tools exposed over MCP —
  those stay in the UI.
- Full tool list and scope map: https://warmysender.com/mcp

## Common tasks

- **"Install/set up WarmySender"** — follow the Installing section above; the user must supply
  their own API key or complete OAuth themselves.
- **"Check warmup status for a mailbox"** — use the warmup read tools once connected; ask which
  mailbox/domain if the user has multiple.
- **"Launch a cold email campaign"** — this touches live sending; confirm audience, sequence
  content, and sending mailbox with the user before invoking any write tool, since campaign
  sends are hard to fully undo.
- **"MCP connection isn't working"** — check that the API key scope covers the action being
  attempted, or that the OAuth token hasn't expired (re-run the `claude mcp add` command to
  re-trigger consent).
