---
name: writing-second-hand-listings
description: "Writes a clear title and description for a second-hand item from its name, condition and the seller's own notes, plus a checklist of what buyers will still ask, using Marka's free listing generator. It never adds a fact the seller did not give. No account and no key; works for any marketplace. Use when the user says 'write a listing for my old bike', 'help me sell this couch', 'make a Facebook Marketplace post for this', 'write an eBay description', or 'what should I say in my ad'."
---
<!-- Generated from plugins/marka/skills/writing-second-hand-listings/SKILL.md by scripts/sync-skills.mjs. Edit the plugin copy, then run the script. -->

# Write a second-hand listing

Turn a seller's notes into a listing title and description they can paste on any marketplace, with Marka's free listing generator. It needs no account and no key, and it only uses the facts the seller gives.

- Endpoint: `https://joinmarka.com/api/tools/listing-generator`, as `GET` with query parameters or `POST` with the same fields as JSON:
  - `name` (required): what the item is, 2 to 120 characters.
  - `condition`: `new`, `like_new`, `good`, `fair` or `for_parts`. Default `good`.
  - `details`: the seller's own notes, one fact per line, up to 1,000 characters.
  - `lang`: `en` or `fr`.
  - `mode`: leave it out (or `template`). The answer's `aiAvailable` says whether `ai` mode is on; it is limited to 5 a day per client.
- Limits: 30 requests a minute and 300 a day per IP address. Errors are RFC 9457 problem details.

## Workflow

1. Ask what the item is, its condition, and the facts a buyer needs: brand and model, size or measurements, age, what is included, any flaw, and pickup or shipping. Use only what the user says. Do not guess a model, size or year.
2. Put each fact on its own line in `details`, map the condition to one of the five values (ask if unsure), and call it as one plain URL. Percent-encode each value yourself (space `%20`, line break between facts `%0A`, `&` `%26`, `#` `%23`, `+` `%2B`, `'` `%27`, `"` `%22`), then fetch it with `curl -s "<url>"` or a web fetch tool:

   ```
   curl -s "https://joinmarka.com/api/tools/listing-generator?name=IKEA%20Poang%20armchair&condition=good&details=Birch%20frame%0ABeige%20cushion%0ASmall%20scratch%20on%20left%20armrest%0APickup%20in%20Montreal"
   ```

   It returns JSON with `title`, `description` and `checklist` (add `-H "Accept: text/markdown"` for Markdown). `POST` with a JSON body works too; build that body with a JSON encoder, never by hand.

3. Show the `title` and `description` ready to copy, then the `checklist` of what buyers will still ask. Offer to add the missing facts and run it again.
4. If the user wants a price, say the generator does not set prices. For what they would keep after fees, use the `comparing-seller-fees-in-canada` skill.

## Rules

- Never add a fact the seller did not give: no invented brand, size, age, accessory or "works perfectly".
- Keep any flaw the seller mentioned in the description. Hiding it costs them the sale later.
- Do not put the seller's phone number, email or home address in the listing. Suggest meeting somewhere public for pickup.
- If the call fails or is rate limited, say so, and offer to write a plain draft by hand from the same facts, clearly marked as your own draft.

## Optional: publish it on Marka

With a Marka account, the same facts become a Marka draft listing that can be published and cross-posted to eBay or Shopify. See the `selling-on-marka` skill and `setup-marka`.
