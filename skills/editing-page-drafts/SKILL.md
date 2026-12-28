---
name: editing-page-drafts
description: "Edits the draft of a BioFlow link-in-bio page: adds, changes, removes, or reorders links, images, products, newsletter signups, booking embeds, and other blocks, renames a page, changes its theme, or creates a new page. Use when the user asks to 'add a link to my YouTube channel', 'update my bio link page', 'rename my page title', 'change my theme', 'move the newsletter block to the top', 'remove this link', 'create a new link in bio page', or edit their creator landing page. Changes the draft only, except a new theme, which visitors see at once; never publishes."
---
<!-- Generated from plugins/bioflow/skills/editing-page-drafts/SKILL.md by scripts/sync-skills.mjs. Edit the plugin copy, then run the script. -->

# Edit a BioFlow page draft

Make the user's page changes on the draft. The live page does not change until the user publishes through the `publishing-pages` skill, with one exception: a new theme preset shows on a published page at once. Everything you write also waits for the person: new blocks and reordering, and on a published page the title, description, header pictures, verified badge and social links, go live only after the person confirms that exact content in the BioFlow editor.

## Connecting and calling the tools

Every tool in this skill comes from the `bioflow` MCP server, the BioFlow connector, and is written here as `bioflow:<tool>`.

- **Tools listed by name:** call them directly, for example `bioflow:page.list`.
- **Only `bioflow:search_tools` and `bioflow:execute_typescript` listed (Code Mode, the default):** call `bioflow:search_tools` first, then call each tool inside `bioflow:execute_typescript` as `external_` plus the tool name with dots swapped for underscores (for example `external_page_list` for `bioflow:page.list`); the program must `return` its result. Scopes, confirmations and gates are identical on both surfaces.
- **"Tool not found":** switch to the Code Mode route instead of retrying the direct call. If `bioflow:search_tools` does not return the tool either, its OAuth scope was not granted; the user reconnects BioFlow and approves that scope.
- **No `bioflow` tools at all:** BioFlow is not connected yet. Follow the `setup-bioflow` skill.

## Tools you will use

- `bioflow:page.list`: the account's pages with slug, public URL, and publish status.
- `bioflow:page.get`: one page's draft and published summaries, the ordered block list, and the `expectedUpdatedAt` snapshot token every write needs.
- `bioflow:page.create`: create a new page.
- `bioflow:page.update_draft`: change page-level fields on the draft, such as the title.
- `bioflow:page.add_block`: append a block to the draft. Returns the new block id.
- `bioflow:page.remove_block`: remove a block an AI assistant added that the person has not changed, confirmed, restored, published or A/B-tested since. Any other block is refused with `FORBIDDEN`, and so is a full-page clear.
- `bioflow:page.reorder_blocks`: change the order of the draft's blocks.

## Workflow

1. Call `bioflow:page.list`. If the account has more than one page and the user did not name one, ask which.
2. Call `bioflow:page.get` and show the current block order in one short list so the user can refer to blocks by position or name.
3. Restate the change in one line ("Add a link block 'YouTube' to https://youtube.com/@name at the end"). For `bioflow:page.remove_block` and `bioflow:page.update_draft`, which delete or overwrite draft content, wait for the user's explicit yes before the write. For a new theme on a published page, name the theme and say that visitors see it at once; "change my theme" is the request, not the yes.
4. Call `bioflow:page.get` again right before each write and pass its fresh `expectedUpdatedAt`. Then call the write tool.
5. After each write, report what changed in the draft and the new block id where one was returned.
6. When the user is done, say the changes are in the draft only (except a new theme, which is live already on a published page), that the person confirms them in the BioFlow editor before they can go live, and offer the `publishing-pages` skill.

## Rules

- Never call `bioflow:page.publish` or `bioflow:page.schedule_publish` from this skill.
- On `STALE_SNAPSHOT`, nothing was written. Call `bioflow:page.get`, show the user what changed, and repeat the write only if it still makes sense.
- Do not invent URLs, product details, or handles. Ask for the link when a block needs one.
- Offer to remove only a block an AI assistant added that the person has not touched since. For any other block, and to empty a page, do not call `bioflow:page.remove_block`: ask the person to remove or hide it in the BioFlow editor. Removing it there deletes it with its form replies and A/B experiments, which is why only the person can.
- On `FORBIDDEN` from `bioflow:page.remove_block`, nothing was removed. Say so and point the person to the BioFlow editor; do not retry.
- You can't change an address (the workspace handle, a page's address, the custom domain). Tell the person to change it in BioFlow.
- The theme's colours and fonts are not held for confirmation: on a published page visitors see a new `themePresetKey` right away, without a publish. Say so, name the theme you would set, and change it only after the user's yes in their next message.
- If the write tools are missing, the user did not grant the page write scope. Say so and tell them to reconnect with it.
