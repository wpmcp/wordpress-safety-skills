# What cannot be undone on a WordPress site

Tell the user before any of these. One plain sentence is enough: "This sends
the customer an email, which cannot be taken back."

| Action | Why it stays changed | What to do instead or first |
|---|---|---|
| Order status change (WooCommerce) | Fires customer and admin emails, can restock items or trigger a refund | State the effect; add an order note instead when the goal is only to record something |
| Refund or payment capture | Money moved at the payment gateway | Human decision; never from an agent on its own |
| Sending email (password reset, new user, newsletters) | Already in someone's inbox | Ask first; use `--skip-email` on WP-CLI commands that support it |
| Cache purge (page cache, CDN, object cache, OPcache) | No before-image; the site is slower while caches refill | Purge once, the narrowest layer that works |
| Ending sessions, revoking application passwords, rotating salts | Users have to log in again; connected tools have to reconnect | Do it last in an incident; warn that you will be disconnected too |
| Deleting a post, product, user or file without a copy | Trash can be emptied; `--force` skips trash; users' content can be reassigned or lost | Draft or trash instead of `--force`; copy files first |
| Raw SQL writes | Skip WordPress hooks, so caches, search indexes and lookup tables drift | Use the WP-CLI or REST command for that object |
| Schema changes (ALTER, DROP, CREATE TABLE) | Outside anything a content restore covers | Describe the migration; let a human run it |
| Plugin or theme update | Can run database migrations that the old version cannot read | Export the database first; update one at a time |
| Webhooks and external API calls | The other service already acted on it | Ask first; test on staging |

## PHP file edits

A PHP file that does not parse takes the whole site down, including wp-admin
and the REST API you might be using to fix it.

1. Copy the file first.
2. Edit the copy, run `php -l <file>`, then move it into place.
3. Load the front page and `/wp-admin/` right after
   (`curl -s -o /dev/null -w "%{http_code}" https://example.com/`).
4. On a 500 or a "critical error" page, put the copy back at once, then
   investigate.
