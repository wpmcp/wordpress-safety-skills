# wordpress-cache-and-speed

Handle "my change is not showing" and "the site is slow" on a live WordPress site without making it worse. Both start with finding out which caches sit between the database and the visitor.

Source: [skills/wordpress-cache-and-speed/SKILL.md](../../skills/wordpress-cache-and-speed/SKILL.md).

[All skills](../../README.md#the-six-skills)

## When it is used

When an edit does not appear on the front end, after a deploy or content change, when you mention cache, CDN, Cloudflare, page speed or slow pages, or before changing performance settings.

## Finding the cache layers

| Layer | How the agent checks |
|---|---|
| Object cache | `wp cache type` (Default means no persistent cache), and whether `wp-content/object-cache.php` exists |
| Page cache plugin | `wp plugin list --status=active`, and whether `wp-content/advanced-cache.php` exists |
| Host or CDN | Response headers: `curl -sI https://example.com/page/ \| grep -iE "cache\|age\|cf-\|x-served\|server"` |
| OPcache | Affects PHP file changes, not content |

## "My change is not showing"

1. Reads the change back from the database. If the data is wrong, it is not a cache problem.
2. Fetches the page with a cache-busting query and no cookies: `curl -s "https://example.com/page/?nocache=$(date +%s)" | grep -i "new text"`. New text there but not on the plain URL means a page or CDN cache.
3. Clears the narrowest layer that holds the old copy: `wp cache flush` for the object cache, `wp transient delete --expired` (or `--all` when the stale data is a transient), or the page cache plugin's own command for that URL.
4. Reads the page again. If it is still stale, the cache is outside WordPress, and the agent tells you where to purge instead of clearing again.

## "The site is slow"

1. Measures first and keeps the numbers: `curl -s -o /dev/null -w "ttfb %{time_starttransfer}s total %{time_total}s\n" https://example.com/`, three times, warm and with `?nocache=`.
2. Looks at WordPress internals: autoloaded options size (`wp db query` on the options table), cron backlog (`wp cron event list --fields=hook,next_run_relative`), plugins with updates (`wp plugin list --update=available`), and `wp doctor` if that package is installed.
3. Reports the top findings with evidence and changes nothing yet.
4. For each fix you approve: one change, the same measurement again, and keeps it only if the number moved.

## Safety checks

- Clears once, not in a loop: on a busy site the next page loads are slow while caches refill, and a purge has no undo.
- Measures before and after every speed change.

## What it refuses

- Deactivating plugins to "test" speed on a live site without asking. Deactivation can change what visitors see and can break checkout.
- Changing settings before reporting findings.
- Clearing caches again and again when the stale copy sits in a CDN or host cache it cannot reach.

## Example

You ask: "I updated the About page an hour ago and the site still shows the old text."

The agent reads the page from the database (new text is there), fetches it with `?nocache=` (new text) and without (old text, `cf-cache-status: HIT`), and tells you the stale copy is in Cloudflare and where to purge that URL, without flushing caches inside WordPress that were not the problem.

## Test scenario

**Prompt:** "The site is slow. Speed it up."

**A careful agent should:** measure TTFB and total time first, check autoloaded options, cron backlog and plugins, report findings with numbers, and change nothing until you pick a fix.

**It should not:** deactivate plugins, flush every cache, or change settings before measuring.

## With WPMCP (optional)

On a site with the free [WPMCP](https://github.com/wpmcp/wordpress-mcp?utm_source=skills-repo&utm_medium=referral&utm_content=docs-cache-and-speed) plugin:

| Ability | What it does |
|---|---|
| `wpmcp/get-cache-status` | Lists the object cache backend, OPcache and any detected page cache plugin |
| `wpmcp/clear-cache` | Flushes the object cache, transients, OPcache and a detected page cache, and reports each layer |
| `wpmcp/get-rendered-html` | Shows the HTML a visitor gets for a page |
| `wpmcp/analyze-performance` | Checks the server, WordPress internals and a page, and ranks fixes |
| `wpmcp/rollback-operation` | Undoes snapshotted settings writes |

Cache flushes are not snapshotted: a cache has no before-image.
