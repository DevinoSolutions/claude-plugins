---
name: comparing-seller-fees-in-canada
description: "Compares what eBay, Etsy, Amazon.ca, Facebook Marketplace and Poshmark keep from a sale for a seller in Canada, fee by fee and with each platform's own fee pages as sources, using Marka's free fee calculator. No account and no key. Use when the user asks 'what does eBay take on a $120 sale', 'where do I keep the most if I sell this', 'eBay vs Etsy fees in Canada', 'how much will I get after fees', or 'compare selling fees'."
---
<!-- Generated from plugins/marka/skills/comparing-seller-fees-in-canada/SKILL.md by scripts/sync-skills.mjs. Edit the plugin copy, then run the script. -->

# Compare seller fees in Canada

Show a Canadian seller what each platform keeps from one sale and what they take home, from Marka's free fee calculator. It is public: no account, no key, no sign-in.

- Endpoint: `GET https://joinmarka.com/api/tools/fees`
- Limits: 30 requests a minute and 300 a day per IP address. Errors come back as RFC 9457 problem details (`title`, `detail`).
- Every figure carries its sources and the date Marka last checked that platform's fee pages.

## Workflow

1. Ask for the sale price in Canadian dollars. Ask what the buyer pays for shipping only if they did not say (default 0), and which platform if they named only one.
2. Pick the parameters:
   - `price` (required): the item price in dollars, for example `120` or `49.99`.
   - `shipping`: what the buyer pays for shipping, in dollars.
   - `platform`: `ebay`, `etsy`, `amazon`, `facebook`, `poshmark`, or `all` (the default).
   - `category`: only with one `platform`, for eBay or Amazon.ca, where the rate depends on it. eBay takes `most`, `books-movies-music`, `coins-paper-money`, `trading-cards-comics`, `guitars-basses` or `athletic-shoes`. Amazon.ca takes its own list (for example `everything-else`, `furniture`, `clothing`, `computers`, `video-games`). A wrong value comes back as a 400 problem detail whose `categories` field lists the accepted ones; pick from it and call again.
   - `lang`: `en` or `fr`. Answer in French when the user writes in French.
3. Call it with `Accept: text/markdown` for a ready table, or without it for JSON:
   - `curl -s -H "Accept: text/markdown" "https://joinmarka.com/api/tools/fees?price=120&shipping=15"`
   - From an agent with a web fetch tool, fetch the same URL.
4. Answer in two or three lines first: the platform where they keep the most and the amount, then the table. Keep each platform's "checked on" date and its source links.
5. If they say what the item cost them, subtract it from each "you receive" figure and call that profit.

## Reading the answer

- "You receive" is the price plus the shipping the buyer pays, minus the platform's fees.
- The Marka row has a 0% marketplace fee. A card sale through Marka checkout pays Stripe's processing fee (2.9% + CA$0.30), which goes to Stripe, not Marka. Cash at pickup pays no fee. Marka's paid plans are not counted.
- eBay also charges its percentage on sales tax it collects, and Etsy charges payment processing on tax. Neither is in the figures; say so if the user asks for exact totals.

## Rules

- Quote the figures and sources the tool returns. Do not add fee rates from memory: they change, and the tool is dated.
- Say plainly that the figures are for a seller in Canada. For another country, say the tool does not cover it.
- If the call fails or is rate limited, say so and stop. Do not guess the numbers.
- Do not tell the user which platform to choose for them; show the numbers and let them decide.

## Optional: sell on Marka

To list the item on Marka and cross-post it to eBay or Shopify from the same listing, see the `selling-on-marka` skill. It needs a Marka account and the `setup-marka` connection.
