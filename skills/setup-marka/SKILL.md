---
name: setup-marka
description: "Connects the Marka MCP server to Claude and verifies it with one read-only call: where to connect in claude.ai, Claude Desktop, Cowork, or Claude Code, what Marka's sign-in and permission screen asks, and how to recover when a tool is missing or a permission was not granted. Use when the user asks to 'set up Marka', 'connect Marka to Claude', 'sign in to Marka', 'why can't Claude see my Marka listings', 'Marka tools are missing', or reports 'Tool not found' or SCOPE_MISSING for a Marka tool."
---
<!-- Generated from plugins/marka/skills/setup-marka/SKILL.md by scripts/sync-skills.mjs. Edit the plugin copy, then run the script. -->

# Set up Marka

Connect the Marka MCP server, confirm it answers, and fix the usual reasons a Marka tool is missing. Sign-in and consent always happen in Marka's own browser pages, never in the chat.

- MCP server key: `marka` (tools are written `marka:<tool>`)
- MCP server URL: `https://joinmarka.com/api/mcp` (streamable HTTP, OAuth 2.1 with PKCE and dynamic client registration)
- Docs: https://docs.joinmarka.com/docs/mcp

## Where to connect

### Claude Code with this plugin

1. The plugin already registers the `marka` server. Run `/mcp`, pick the Marka server, and choose **Authenticate**, or just ask a Marka question and follow the sign-in link Claude opens.
2. Without the plugin, add the server by hand: `claude mcp add --transport http marka https://joinmarka.com/api/mcp`, then authenticate from `/mcp`.
3. For a script or CI job with no browser, a Marka API key (`mk_...`, created in Marka's settings) works on the same URL as an `x-api-key` header. Never paste a key into the chat.

### claude.ai, Claude Desktop, and Cowork

Add Marka as a custom connector:

1. Open Settings > Connectors and select **Add custom connector**.
2. Name it Marka and enter `https://joinmarka.com/api/mcp` as the URL.
3. Select **Connect**, sign in to Marka, and approve the permissions page.
4. On a Team or Enterprise plan, an Owner may need to allow custom connectors first.

## What the sign-in asks

Marka asks you to sign in the usual way, then shows the client asking and where it will send you back to, with one checkbox per permission tier: Read your data (always on); Create and edit; Delete, publish or send; Billing and subscription; Profile, preferences, account deletion; Connected services; Support tickets; API keys. Untick any tier you do not want. A tool whose tier you did not grant answers `SCOPE_MISSING`. Settings > Connected apps in Marka lists every client you approved and disconnects it at once.

Browsing and searching needs only Read. Drafting a listing needs Create and edit. Publishing, pausing or removing a listing and cancelling an order need Delete, publish or send, and each of those still asks for a second, confirmed call.

## Verify the connection

Make one read-only call and report what came back in a sentence.

Call `marka:get_profile` if it is listed by name. If only `marka:search_tools` and `marka:execute_typescript` are listed (Code Mode, the default), call `marka:search_tools`, then run `marka:execute_typescript` with `return await external_get_profile({});`. It returns the account's name, whether its email is confirmed, and its plan. That answer means Marka is connected; say so and continue with the user's task. If the email is not confirmed, mention that publishing needs it (`resend_verification_email` sends the message again).

## When a tool is missing

- **"Tool not found" on a named tool:** switch to `marka:search_tools` then `marka:execute_typescript` instead of retrying the direct call. Inside the sandbox every tool is `external_<tool>`.
- **`execute_typescript` came back with `success: false`:** read its `error`. A refused call throws inside the program, so the outer call can succeed while the program failed.
- **`SCOPE_MISSING`:** the tier behind that tool was not granted. Call `external_request_scopes({ tiers: ["write"] })` (with the tier the refusal names) and give the user the link it returns.
- **An authentication error, or no `marka` tools at all:** the connector is not connected or was disconnected in Marka (Settings > Connected apps). Repeat the steps under "Where to connect".
- **`TOOL_FAILED`:** wait a moment and retry a read once; never retry a write without checking whether it landed.

## Rules

- Never ask the user for a Marka password, API key, or access token in the chat. OAuth happens in the browser.
- Links Marka returns (payments, eBay, Shopify, Stripe, Easyship, more permissions) end in `/go/<id>`, work once, expire after 15 minutes, and only for that account. Hand them to the user; never open them yourself.
- Do not change Marka settings, plans, or connections on the user's behalf while setting up. The verification call reads only.
