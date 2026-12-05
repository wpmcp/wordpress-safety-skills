---
name: wordpress-safe-changes
description: Change a live WordPress or WooCommerce site without leaving it broken. Use before any write to posts, pages, products, options, users, themes or plugins on a production or client site, when the user asks to edit, update, fix or bulk-change something, or when an earlier change needs undoing.
license: GPL-2.0-or-later
compatibility: Any agent with shell access to WP-CLI, or to the WordPress REST API with an application password. WPMCP is optional.
metadata:
  maintainer: WPMCP
  source: https://github.com/wpmcp/wordpress-safety-skills
---

# Safe changes on a live WordPress site

A live site has visitors, orders and editors working at the same time as you.
The goal is not to never make a mistake; it is to make every change small,
checked and reversible, and to say plainly when something cannot be undone.

## Before you write

1. Confirm which site you are on. Run `wp option get siteurl` (or read
   `/wp-json/` over REST) and say the URL back to the user. Staging and
   production often look identical.
2. Ask whether a staging copy exists. If it does, do the change there first.
3. Read the current state of the thing you are about to change. Never write
   blind:
   - `wp post get <id> --fields=ID,post_title,post_status,post_modified_gmt`
   - `wp option get <name> --format=json`
   - `wp post meta get <id> <key>`
   - REST: `GET /wp-json/wp/v2/posts/<id>?context=edit`
4. Save the "before" value somewhere you can paste it back from (your own
   notes in the conversation are fine for one value; a file for more).

## The loop: read, smallest write, read back, undo

1. **Read** (above).
2. **Smallest write.** Change one field, not the whole object. Prefer
   `wp post update <id> --post_title="..."` over rewriting `post_content`, and
   `wp post meta update` over re-saving the post.
3. **Read back** with the same command you used to read, and confirm the
   result is what the user asked for. Check the front end for anything
   visible (`curl -s https://example.com/page/ | grep -i "new text"`).
4. **Undo instead of stacking fixes.** If the result is wrong, put the before
   value back first, then try again. Corrections on top of a bad state
   compound; a restore does not.

For a batch (many posts, many products), do one item, check it, then the rest
in small groups, reading back each group. Stop at the first surprise.

## Undo without a plugin

WordPress has no general undo. Make your own before the write:

- **Content:** post revisions. `wp post list --post_type=revision
  --post_parent=<id> --fields=ID,post_modified` lists them; restore by
  copying the revision's content back with `wp post update`. Revisions do
  not cover meta, terms or options, and some sites disable them
  (`WP_POST_REVISIONS`).
- **Options and meta:** read and save the value first (`--format=json`), then
  write it back the same way.
- **Anything larger:** `wp db export before-<task>.sql` (keep it outside the
  web root, delete it when the job is done, and never commit it). Restoring a
  full export also rolls back every order and comment since, so it is a last
  resort on a store.
- **Files:** copy the file before editing (`cp functions.php
  functions.php.bak-<date>`), and check PHP syntax before it goes live
  (`php -l file.php`). See `references/what-cannot-be-undone.md`.

## What cannot be undone (say it before you do it)

Emails sent, webhooks fired, payments captured or refunded, cache purges,
sessions ended, files deleted without a copy, and anything an external service
already received. Read `references/what-cannot-be-undone.md` before any of
those, and tell the user in one sentence what will stay changed.

## Access: a dedicated user, the narrowest role

- Work as a dedicated WordPress user for the agent, not a person's account,
  so changes are attributable.
- Give it the narrowest role that does the job (Editor for content, Shop
  manager for a store), not Administrator by default.
- Over REST, use an application password for that user, and revoke it when
  the work ends.
- If a command is refused for permissions, report it. Do not route around a
  refusal through another door (raw SQL, a different user, a file edit).

## What to tell the user

Before a risky change, say what you will change, how you will check it and how
you would undo it: "I will change the hero heading; I saved the old text and
can put it back in one command." After it, say what changed and what you read
back to confirm it.

## With WPMCP (optional)

If the site runs the free [WPMCP](https://github.com/wpmcp/wordpress-mcp?utm_source=skills-repo&utm_medium=referral&utm_content=wordpress-safe-changes)
plugin, the agent gets this loop built in: each supported write takes a
snapshot first, a failed check after the write rolls it back on its own, and
undo is one call.

- `wpmcp/list-operations` shows recent changes, newest first, with session ids.
- `wpmcp/rollback-operation` undoes one change; `wpmcp/rollback-session`
  undoes a whole agent session in reverse order.
- Free sites keep the last 20 changes individually reversible.
