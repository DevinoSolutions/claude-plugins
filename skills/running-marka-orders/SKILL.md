---
name: running-marka-orders
description: "Runs a seller's Marka orders from Claude: lists new orders, accepts or cancels them, sets up an in-person pickup and completes the handover with the buyer's one-time code, or packs and ships a shipping order with the seller's own carrier and its tracking number. Use when the user says 'do I have new Marka orders', 'accept the order', 'set the pickup for Saturday', 'the buyer is here with a code', 'ship this order', or 'where is the parcel'. Needs a Marka account and the Marka connector (see setup-marka)."
---
<!-- Generated from plugins/marka/skills/running-marka-orders/SKILL.md by scripts/sync-skills.mjs. Edit the plugin copy, then run the script. -->

# Run Marka orders

Every Marka order is on one of two rails. **Direct**: the buyer pays the seller in person, usually at a pickup, and the handover is proved with a one-time code. **Checkout**: the buyer paid by card through Stripe, and the order is either picked up or shipped.

Tools are called directly (`marka:<tool>`) or, in Code Mode, inside `marka:execute_typescript` as `external_<tool>(...)`. If a tool is missing, see `setup-marka`.

## See orders

- `list_orders({ role: "seller" })` lists orders on the seller's listings, newest first (optionally filter by `status`). `get_order({ orderId })` shows one.
- Seller orders include the buyer's shipping details. Use them only for the task at hand and do not repeat them back unless needed.
- `get_order_messages` reads an order's chat; `send_order_message` replies. The text goes out exactly as written, so show it to the seller first.

## Accept or cancel

- `accept_order({ orderId })` accepts and notifies the buyer.
- `cancel_order({ orderId, reason })` works before acceptance and is two-step: tell the seller what will happen, then repeat with the `confirmToken` after their yes.

## Pickup orders

1. `schedule_pickup` proposes the meetup: ask the seller for the time (`scheduledAt`) and the place (`addressLine1`, `city`, `country`). Suggest a public place. `reschedule_pickup` moves it.
2. On the day, either side can `pickup_check_in`.
3. To hand over, ask the seller for the code the buyer shows and call `confirm_pickup({ orderId, method: "otp", code })` (or `method: "qr"` with the QR token). Five wrong codes lock the order for 15 minutes, so never guess a code.

## Shipping orders

1. `pack_order({ orderId })` once the item is packed.
2. Carrier quotes and labels through Easyship are planned and not available yet: say so if the seller asks, and go to step 4. Once they are there: with Easyship connected (`get_connect_links({ provider: "easyship" })`), `get_shipping_rates` quotes carriers for the seller's real ship-from address and parcel size. Ask for them; never use placeholders.
3. `buy_shipping_label` buys the label the seller picks; the cost goes to their Easyship account, so confirm the courier and price first. `cancel_shipping_label` voids an unused one.
4. Without a bought label, `dispatch_shipment` records the carrier and tracking number the seller gives you. The buyer is emailed.
5. `track_shipment` checks a tracking number or Easyship shipment id.

## Rules

- Never accept, cancel, buy a label, or send a message without the seller's yes.
- Never invent a code, a tracking number, an address, or parcel measurements.
- Links from `get_connect_links` end in `/go/<id>`, work once and expire in 15 minutes. Give them to the seller; never open them yourself.
