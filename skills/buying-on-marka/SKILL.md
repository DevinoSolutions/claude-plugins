---
name: buying-on-marka
description: "Finds and buys second-hand items on Marka from Claude: searches active listings by keywords and price, shows a listing and its seller, saves items and searches, messages the seller, and places an order paid in person or returns a card checkout link. Use when the user says 'find a used road bike under $400 on Marka', 'what's for sale on Marka', 'show me that listing', 'message the seller', 'save this search', or 'buy it'. Needs a Marka account and the Marka connector (see setup-marka)."
---
<!-- Generated from plugins/marka/skills/buying-on-marka/SKILL.md by scripts/sync-skills.mjs. Edit the plugin copy, then run the script. -->

# Buy on Marka

Tools are called directly (`marka:<tool>`) or, in Code Mode, inside `marka:execute_typescript` as `external_<tool>(...)`. If a tool is missing, see `setup-marka`.

## Find items

- `search_listings({ query, minPrice, maxPrice, limit })` searches active listings. Prices are in **cents**: "under $400" is `maxPrice: 40000`. An empty `query` with a price range browses everything in that range.
- Show a short list: title, price in dollars, condition, city. Then `get_listing({ id })` for the one the user picks, and `get_seller_info({ listingId })` for the seller's name and how many active listings they have.
- `list_categories` returns every category with its listing count; call it once.
- Save for later: `favourite_listing` / `unfavourite_listing` / `list_favourites`, and `save_search` (its `maxPrice` is in dollars) / `list_saved_searches` / `delete_saved_search`.

## Ask the seller

`start_conversation({ sellerId, listingId })` opens or reuses a thread, and `send_message({ threadId, body })` sends. Show the message to the user before sending; it goes out exactly as written. `get_thread_messages` reads the replies.

## Buy

1. Ask whether they want to pick it up or have it shipped (`fulfillmentMode: "PICKUP"` or `"SHIPPING"`). Never choose for them.
2. To pay by card: `checkout_order({ listingId, fulfillmentMode })` returns a one-click Stripe Checkout link. Give it to the user; card details are entered there, never in chat. It is refused when the seller does not take cards.
3. To pay the seller in person: `create_order({ listingId, fulfillmentMode })` places a Direct order. The seller accepts it and proposes a pickup time and place.
4. Follow up with `list_orders({ role: "buyer" })` and `get_order`.
5. At a pickup, the buyer shows the seller their one-time code. `accept_pickup` or `reject_pickup` (ask for the reason) records the buyer's decision on the item. For a shipped item, `confirm_delivery` once it arrives.
6. After an eligible order, `submit_review` posts the buyer's own rating and words. Ask for them; never write the review for the user.

## Rules

- Never place an order or send a message without the user's yes.
- Checkout links end in `/go/<id>`, work once and expire in 15 minutes. Hand them over; never open them yourself.
- If a listing looks like a scam, `report_listing` sends it to Marka moderation, with the user's reason. For a suspicious payment request outside Marka, see `checking-e-transfer-scams`.
