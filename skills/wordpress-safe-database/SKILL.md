---
name: wordpress-safe-database
description: Query and change a WordPress database without corrupting it. Use when the user asks for SQL, wp db query, a report across tables, cleanup of orphaned rows, a custom plugin table, or any direct database read or write on a WordPress or WooCommerce site.
license: GPL-2.0-or-later
compatibility: Any agent with shell access to WP-CLI (wp db commands) or a MySQL client for the site. WPMCP is optional.
metadata:
  maintainer: WPMCP
  source: https://github.com/wpmcp/wordpress-safety-skills
---

# Safe database work on WordPress

Direct SQL is for what the WordPress APIs cannot answer: a report across
tables, a plugin's custom table, a diagnosis of orphaned rows. It is not a
shortcut around them.

The rule: **if a WP-CLI or REST command can do it, use that command.** A raw
`UPDATE` on `wp_posts` skips the save hooks, so caches stay stale, search
indexes drift, translations unlink, and WooCommerce lookup tables go out of
sync with the products they describe. The site looks fine and is quietly
wrong.

## Inspect before you query

1. Find the table prefix. Never assume `wp_`:
   `wp config get table_prefix`, then `wp db tables --all-tables-with-prefix`.
   On multisite, each site has its own tables (`wp_2_posts`); check
   `wp site list` and target the right one with `--url=`.
2. Read the columns you are about to use:
   `wp db query "DESCRIBE <prefix>postmeta"`. A guessed column that exists
   with a different meaning is a bug, not an error.

## Keep reads bounded

- Count first, then read a page: `SELECT COUNT(*) ...`, then `... LIMIT 50`.
- Select the columns you need, not `*`.
- Never read credentials: `user_pass`, `session_tokens` in usermeta,
  `user_activation_key`, application passwords. They are never needed for a
  task; `wp user list --fields=ID,user_login,roles` gives what is.
- Prefer `wp db query --skip-column-names` or `--format` options of the
  object commands over dumping raw rows into the conversation.

## Writes

Before any `INSERT`, `UPDATE` or `DELETE`, answer two questions out loud:

- Is there a command for this? `wp post update`, `wp post meta update`,
  `wp option update`, `wp user update`, `wp term update`,
  `wp wc product update`, `wp search-replace`. If yes, use it.
- Which hooks am I skipping? If you cannot name them, you do not know enough
  to bypass them.

When a raw write is the right tool (cleaning a plugin's own table, say):

1. **Back up first:** `wp db export before-<task>.sql --tables=<table>` for
   the table you touch, or the whole database for anything wider. Keep it
   outside the web root; delete it when done.
2. Run the matching `SELECT` and show the user the exact rows and the count.
3. Get a yes on that row set.
4. Write with a `WHERE` clause tight enough that the affected count matches
   the count you showed. Never write without a `WHERE`.
5. Read back and confirm the count.

For URL or domain changes use `wp search-replace old new --dry-run` first,
then without `--dry-run`. It handles serialized data; a raw `REPLACE()` breaks
it.

## Schema changes

Do not. Adding, dropping or altering tables or columns is not something to do
on someone's live site during a chat. Describe the migration and let a human
run it.

## With WPMCP (optional)

On a site with the free [WPMCP](https://github.com/wpmcp/wordpress-mcp?utm_source=skills-repo&utm_medium=referral&utm_content=wordpress-safe-database)
plugin, `wpmcp/list-tables`, `wpmcp/describe-table` and `wpmcp/query` give the
same inspection over MCP (`wpmcp/query` is read-only). Row writes go through
`wpmcp/insert-row`, `wpmcp/update-rows` and `wpmcp/delete-rows`, which are off
until the site owner enables database writes; updates and deletes need an
equality `WHERE` and `confirm: true`, and are snapshotted so
`wpmcp/rollback-operation` restores the rows when the table has a primary key.
`wpmcp/trigger-backup` takes a site backup before a bulk job. A snapshot
restores rows, not consequences, so the rules above still apply.
