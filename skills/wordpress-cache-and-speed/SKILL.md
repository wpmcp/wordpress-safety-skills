---
name: wordpress-cache-and-speed
description: Handle "my change is not showing" and "the site is slow" on a live WordPress site without making it worse. Use when an edit does not appear on the front end, after a deploy or content change, when the user mentions cache, CDN, Cloudflare, page speed or slow pages, or before changing performance settings.
license: GPL-2.0-or-later
compatibility: Any agent with WP-CLI and curl for the site. WPMCP is optional.
metadata:
  maintainer: WPMCP
  source: https://github.com/wpmcp/wordpress-safety-skills
---

# Caches and speed on a live WordPress site

Two different requests arrive as "my change is not showing" and "the site is
slow". Both start with finding out which caches sit between the database and
the visitor.

## Find the cache layers

- **Object cache:** `wp cache type` (Default means none persistent; Redis or
  Memcached means one), and `ls wp-content/object-cache.php`.
- **Page cache plugin:** `wp plugin list --status=active` and look for cache
  plugins; `ls wp-content/advanced-cache.php`.
- **Host or CDN:** response headers.
  `curl -sI https://example.com/page/ | grep -iE "cache|age|cf-|x-served|server"`.
  `cf-cache-status: HIT` is Cloudflare; `x-cache`, `age` and host-specific
  headers point at a proxy cache.
- **OPcache:** affects PHP file changes, not content.

## "My change is not showing"

1. Read the change back from the database with the command that made it. If
   the data is wrong, it is not a cache problem.
2. Fetch the page with a cache-busting query and without cookies:
   `curl -s "https://example.com/page/?nocache=$(date +%s)" | grep -i "new text"`.
   New text there but not on the plain URL means a page or CDN cache.
3. Clear the narrowest layer that holds the old copy:
   - object cache: `wp cache flush`
   - transients: `wp transient delete --expired` (or `--all` if the stale
     data is a transient)
   - a page cache plugin: its own CLI command or purge button, for that URL
     if it supports it
4. Read the page again. If it is still stale, the cache is outside WordPress
   (CDN or host): tell the user where to purge, rather than clearing again.

Clearing caches on a busy site makes the next page loads slow while caches
refill. Clear once, not in a loop. A purge has no undo.

## "The site is slow"

1. Measure first, before any change, and keep the numbers:
   `curl -s -o /dev/null -w "ttfb %{time_starttransfer}s total %{time_total}s\n" https://example.com/`
   three times, cache warm and with `?nocache=`.
2. Look at WordPress internals:
   - autoloaded options size:
     `wp db query "SELECT ROUND(SUM(LENGTH(option_value))/1024) AS kb FROM $(wp db prefix)options WHERE autoload IN ('yes','on','auto-on','auto')"`
   - cron backlog: `wp cron event list --fields=hook,next_run_relative`
     (many overdue events means cron is not running)
   - plugin count and `wp plugin list --update=available`
   - `wp doctor` if the package is installed
3. Report the top findings with their evidence. Do not change anything yet.
4. For each fix the user approves: make one change, measure again the same
   way, and keep it only if the number moved. Undo it if it did not.

Do not deactivate plugins to "test" speed on a live site without asking:
deactivation can change what visitors see and can break checkout.

## With WPMCP (optional)

On a site with the free [WPMCP](https://github.com/wpmcp/wordpress-mcp?utm_source=skills-repo&utm_medium=referral&utm_content=wordpress-cache-and-speed)
plugin, `wpmcp/get-cache-status` lists the cache layers, `wpmcp/clear-cache`
flushes the object cache, transients, OPcache and a detected page cache and
reports each layer, `wpmcp/get-rendered-html` shows what the page serves, and
`wpmcp/analyze-performance` checks the server, WordPress internals and the page
and ranks fixes. Settings writes are snapshotted and undone with
`wpmcp/rollback-operation`; cache flushes are not.
