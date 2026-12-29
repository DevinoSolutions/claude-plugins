# Marka plugin for Claude

Buy and sell second-hand items from Claude. Three skills work with no account at all, on Marka's free public tools: compare seller fees in Canada, check an e-Transfer or buyer message for known scams, and write a listing from your notes. With a Marka account, the connector lists and publishes items, runs pickups and shipping, and finds items to buy. The skills ask you before anything is published, cancelled or removed. Cross-posting to eBay and Shopify and buying carrier labels through Easyship are planned and not available yet.

## Install

```
/plugin marketplace add DevinoSolutions/claude-plugins
/plugin install marka@devino
```

Skills only: `npx skills add DevinoSolutions/claude-plugins --skill writing-second-hand-listings` (or any skill below). The connector alone: add `https://joinmarka.com/api/mcp` as a custom connector.

## No account needed

These call Marka's free tools at `https://joinmarka.com/api/tools/*` (no key, no sign-in, 30 requests a minute and 300 a day per IP; the full description is at `https://joinmarka.com/api/tools/openapi.json`):

| Skill | Use it when |
|---|---|
| `comparing-seller-fees-in-canada` | "What does eBay take on a $120 sale?", "Where do I keep the most, eBay or Etsy?" |
| `checking-e-transfer-scams` | "Is this e-Transfer real?", "The buyer says the money is pending until I send tracking" |
| `writing-second-hand-listings` | "Write a listing for my old bike", "Make a Facebook Marketplace post for this couch" |

## With a Marka account

Remote MCP server `https://joinmarka.com/api/mcp` (OAuth 2.1 with PKCE and dynamic client registration). On the first tool call Claude opens Marka's sign-in. Marka then shows the client asking and one checkbox per permission tier (read your library and account; create and edit; delete; billing and plan; account; connected services; support tickets; API keys). Read is always on; untick any other tier you do not want.

By default the server runs in Code Mode: `tools/list` shows `search_tools` and `execute_typescript`, and the operations are called inside `execute_typescript` as `external_<name>` functions with the same permissions. Publishing on Marka, pausing, removing and cancelling take two calls: the first returns `CONFIRMATION_REQUIRED` with a `confirmToken` valid for ten minutes, and the skills show you what will happen and wait for your yes before the second. Anything that needs your browser (card checkout, connecting Stripe) comes back as a one-time link.

| Skill | Use it when |
|---|---|
| `selling-on-marka` | "Sell my bike on Marka", "Publish my draft", "Take my listing down" |
| `running-marka-orders` | "Do I have new orders?", "Set the pickup for Saturday", "The buyer is here with a code", "Ship this order" |
| `buying-on-marka` | "Find a used road bike under $400", "Message the seller", "Buy it" |
| `setup-marka` | "Connect Marka to Claude", "Marka tools are missing", "Tool not found" |

Review and disconnect connected apps under Settings > Connected apps in Marka.

## Links

- Docs: https://docs.joinmarka.com/docs/mcp
- Privacy: https://joinmarka.com/en/privacy
- Terms: https://joinmarka.com/en/terms
- Support: support@devino.ca
