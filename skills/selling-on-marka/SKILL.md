---
name: selling-on-marka
description: "Lists an item for sale on Marka from Claude: turns the seller's facts into a draft listing, publishes it after the seller agrees, and pauses, edits or removes listings later. Use when the user says 'sell my bike on Marka', 'create a Marka listing', 'publish my draft', 'what am I selling on Marka', or 'take my listing down'. Needs a Marka account and the Marka connector (see setup-marka)."
---
<!-- Generated from plugins/marka/skills/selling-on-marka/SKILL.md by scripts/sync-skills.mjs. Edit the plugin copy, then run the script. -->

# Sell on Marka

One Marka listing is the source of truth. It can be bought on Marka (in-person pickup paid directly, or card checkout through Stripe, with pickup or shipping). Cross-posting to eBay and Shopify is planned and not available yet.

Tools are called directly (`marka:<tool>`) or, in Code Mode, inside `marka:execute_typescript` as `external_<tool>(...)`. If a tool is missing, see `setup-marka`.

## Create a draft

1. Gather the facts from the seller: title, what it is and its condition (`new`, `refurbished`, `like_new`, `good`, `fair`, `for_parts`), price, city, and how it can be bought:
   - `pickupEnabled` (local pickup) and/or `shippingEnabled` (needs `shippingFlatAmount`).
   - `directEnabled` (paid in person, no card) and/or `checkoutEnabled` (card via Stripe; the seller must finish Stripe onboarding first).
   Use only facts the seller gives. For a description, the `writing-second-hand-listings` skill writes one from their notes.
2. Pick `categoryPath` from `list_categories` (call it once; it returns the complete set). It is a lowercase slash path such as `electronics/cameras`, never another marketplace's number.
3. Prices are in **cents**: CA$120 is `price: 12000`, flat shipping of CA$15 is `shippingFlatAmount: 1500`. Read the amount back to the seller in dollars.
4. Show the draft in a few lines and ask for a yes. Once they agree, call `create_listing_draft` right away with those values. Do not restate the listing in prose instead of calling it.
5. Photos: pass public image addresses in `imageUrls`. Otherwise tell the seller to add photos in the Marka app.
6. Change a draft with `update_listing_draft` (`draftId` plus the fields that change).

## Publish

1. Tell the seller the title, the price, and how it can be bought, and get their agreement.
2. Call `publish_listing({ listingId })`. The first call answers `CONFIRMATION_REQUIRED` with a `confirmToken`. Repeat the same call with that token only after the seller said yes; it works once, for ten minutes.
3. A refusal names what is missing: a confirmed email (`resend_verification_email`), a fulfilment and a payment option, stock, or Stripe onboarding for checkout (`get_connect_links({ provider: "stripe" })`). Free plans hold 50 active listings.

## Cross-post (planned, not available yet)

If the seller asks for eBay or Shopify, say that Marka cannot be connected to them yet. The steps below are for when it can.

- **Shopify (every plan):** needs the store connected (`get_connect_links({ provider: "shopify", shopDomain })`, ask for the `.myshopify.com` address) and a location (`discover_shopify_locations`, then `save_shopify_location` with the seller's choice). Then `publish_to_shopify({ listingId })`.
- **eBay (Pro plan):** needs eBay connected (`get_connect_links({ provider: "ebay" })`) and the three eBay policies chosen (`discover_ebay_policies`, then `save_ebay_policies` with the seller's choice, or `create_default_ebay_policies` when they have none). Then `publish_to_ebay({ listingId })`.
- `list_channel_listings` shows where each listing is posted, its sync mode and any drift. A listing changed on eBay or Shopify shows as drift: ask whether to keep Marka's version or pull the marketplace's, then `acknowledge_drift`.
- `load_ebay_import_candidates` and `import_ebay_listing` bring existing eBay listings into Marka.

## Manage listings

- `list_my_listings` (optionally `status`) shows drafts, active, paused, sold and removed listings.
- `pause_listing` takes a listing off the market and keeps it. `remove_listing` removes it and ends its eBay and Shopify copies; it is refused while an order is in progress. Both are two-step: show what will happen, then repeat with the `confirmToken` after a yes.

## Rules

- Never publish, cross-post, pause or remove without the seller's explicit yes for that listing. `publish_to_ebay` and `publish_to_shopify` do not ask on the server, so ask before the call.
- Never invent a fact, a price, or a category. Ask.
- Links from `get_connect_links` end in `/go/<id>`, work once and expire in 15 minutes. Give them to the seller; never open them yourself.
- `QUOTA_EXCEEDED` means a plan limit: say which, and offer `list_plans`. Never start an upgrade without being asked.
