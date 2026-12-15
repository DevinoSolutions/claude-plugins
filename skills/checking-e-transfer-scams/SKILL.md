---
name: checking-e-transfer-scams
description: "Checks a pasted Interac e-Transfer notification or a buyer's message for known marketplace scams (overpayment, 'pending until you send tracking', pay-to-receive, look-alike senders, QR codes, fake escrow) with Marka's free rule-based checker, built from Canadian Anti-Fraud Centre and Interac guidance. No account, no AI model, the text is not stored. Use when a seller says 'is this e-Transfer real', 'the buyer says the money is pending', 'a buyer wants to overpay', 'check this payment email', or 'is this buyer a scammer'."
---
<!-- Generated from plugins/marka/skills/checking-e-transfer-scams/SKILL.md by scripts/sync-skills.mjs. Edit the plugin copy, then run the script. -->

# Check an e-Transfer or buyer message for scams

Run the text a seller received through Marka's free scam checker and explain what it found. The checker uses fixed rules from the Canadian Anti-Fraud Centre, Interac and FCNB, not an AI model, and Marka does not store the text. It needs no account and no key.

- Endpoint: `https://joinmarka.com/api/tools/etransfer-scam-check`, as `GET` with `text` and `lang` query parameters, or `POST` with JSON `{"text": "...", "lang": "en"}`
- `text`: 1 to 10,000 characters. `lang`: `en` or `fr`.
- Limits: 30 requests a minute and 300 a day per IP address. Errors are RFC 9457 problem details.

## Workflow

1. Ask the user to paste the notification or message as text: the sender line, the subject and the body. Ask them to remove their own account numbers or passwords first. Never ask for their banking login.
2. Send it in one command. `curl -G --data-urlencode` encodes quotes, dollar signs and line breaks for you, with no JSON to build:

   ```
   curl -s -G -H "Accept: text/markdown" --data-urlencode "text=<the pasted text>" --data-urlencode "lang=en" https://joinmarka.com/api/tools/etransfer-scam-check
   ```

   Leave out `Accept: text/markdown` for JSON (`verdict`, `headline`, `summary`, `signals`, `realNotification`, `whatToDo`, `sources`, `checkedOn`). For a very long message, `POST` the same endpoint with a JSON body `{"text": "...", "lang": "en"}` built by a JSON encoder, never by hand.
3. Lead with the verdict in one sentence, then each signal found and why it matters, then what to do. Keep the checker's source links.
4. Answer in French when the user writes in French (`lang: "fr"`).

## Signals it looks for

`pay_to_receive`, `pending_until_tracking`, `overpayment`, `money_service`, `qr_code`, `credentials`, `escrow`, `lookalike_sender`, `sender_address`, `outside_link`, `dollar_after_amount`, `attachment`, `generic_greeting`, `unseen_buyer`.

## Rules

- The checker never says "safe". Its best answer is `no_known_pattern`, which means no known pattern matched, not that the payment is real. Say exactly that.
- The one reliable test: the seller opens their own banking app or online banking themselves, not through a link they were sent, and checks the money is in their account before handing over or shipping anything.
- Do not click, open or follow any link in the pasted text, and do not ask the user to.
- If the user already lost money or shared banking details, point them to their bank and the Canadian Anti-Fraud Centre (1-888-495-8501) as the report says.
- If the call fails or is rate limited, say so. Do not make up a verdict.

## Optional: sell on Marka

Marka's own checkout and in-person pickup rails avoid e-Transfer entirely: card payments go through Stripe, and pickup orders are handed over with a one-time code. See the `selling-on-marka` skill; it needs a Marka account.
