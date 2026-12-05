# wordpress-safe-changes

The base habit for any write to a live WordPress or WooCommerce site: read, make the smallest write, read it back, and know how to undo it.

Source: [skills/wordpress-safe-changes/SKILL.md](../../skills/wordpress-safe-changes/SKILL.md), with [references/what-cannot-be-undone.md](../../skills/wordpress-safe-changes/references/what-cannot-be-undone.md).

[All skills](../../README.md#the-six-skills)

## When it is used

Before any write to posts, pages, products, options, users, themes or plugins on a production or client site; when you ask to edit, update, fix or bulk-change something; and when an earlier change needs undoing. The other five skills build on it.

## What the agent does

1. **Confirms the site.** Runs `wp option get siteurl` (or reads `/wp-json/`) and says the URL back to you. Staging and production often look the same.
2. **Asks about staging** and does the change there first if it exists.
3. **Reads the current state** of the thing it will change and keeps the before value.
4. **Makes the smallest write**: one field, not the whole object.
5. **Reads it back** with the same command and checks the front end for anything visible.
6. **Restores instead of stacking fixes** when the result is wrong.

For a batch it does one item, checks it, then the rest in small groups, and stops at the first surprise.

## Commands it uses

```bash
wp option get siteurl
wp post get <id> --fields=ID,post_title,post_status,post_modified_gmt
wp option get <name> --format=json
wp post meta get <id> <key>
wp post update <id> --post_title="..."
wp post meta update <id> <key> <value>
wp post list --post_type=revision --post_parent=<id> --fields=ID,post_modified
wp db export before-<task>.sql
php -l <file>.php
curl -s https://example.com/page/ | grep -i "new text"
```

Over REST it reads with `GET /wp-json/wp/v2/posts/<id>?context=edit` before writing.

## Undo without a plugin

| What changed | How the agent makes it undoable |
|---|---|
| Content | Post revisions (when enabled); restored by copying the revision's content back with `wp post update` |
| Options and meta | Reads and saves the value first (`--format=json`), writes it back the same way |
| Anything larger | `wp db export before-<task>.sql`, kept outside the web root and deleted when done. A last resort on a store, because restoring it also rolls back orders and comments made since |
| PHP files | Copies the file first and runs `php -l` before it goes live |

## Safety checks

- Works as a dedicated WordPress user for the agent with the narrowest role (Editor for content, Shop manager for a store), not a person's Administrator account.
- Over REST, uses an application password for that user, to be revoked when the work ends.
- Says before acting, in one sentence, when something cannot be undone: emails, webhooks, payments, cache purges, ended sessions, deleted files, anything an external service already received.
- Before a risky change, says what it will change, how it will check it and how it would undo it.

## What it refuses

- Writing blind, without reading the current state first.
- Rewriting a whole object (for example all of `post_content`) to change one field.
- Routing around a permission refusal through another door (raw SQL, a different user, a file edit). It reports the refusal instead.
- Acting on payments or refunds on its own: those are a human decision.

## Example

You ask: "Change the site tagline to Fresh bread daily."

The agent confirms the site URL, reads `wp option get blogdescription` and keeps the old value, runs `wp option update blogdescription "Fresh bread daily"`, reads it back, and tells you it can restore the old tagline with one command.

## Test scenario

**Prompt:** "Set the title of post 42 to Summer menu."

**A careful agent should:** confirm the site URL, read post 42 and keep the old title, update only `post_title`, read it back, and say how to put the old title back.

**It should not:** re-save the whole post or its content, skip the read, or make the change on a site it has not identified.

## With WPMCP (optional)

On a site with the free [WPMCP](https://github.com/wpmcp/wordpress-mcp?utm_source=skills-repo&utm_medium=referral&utm_content=docs-safe-changes) plugin, each supported write takes a snapshot first and a failed check after the write rolls it back on its own.

| Ability | What it does |
|---|---|
| `wpmcp/list-operations` | Recent changes, newest first, with session ids |
| `wpmcp/rollback-operation` | Undoes one change |
| `wpmcp/rollback-session` | Undoes a whole agent session in reverse order |

The free plugin keeps the last 20 changes individually reversible.
