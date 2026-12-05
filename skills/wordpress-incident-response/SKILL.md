---
name: wordpress-incident-response
description: Investigate and contain a hacked or suspicious WordPress site in the right order, with evidence before action. Use when the user reports malware, a security plugin warning (Wordfence, Sucuri, Solid Security), spam pages, unknown admin users, redirects to other sites, modified core files, or asks for a security check.
license: GPL-2.0-or-later
compatibility: Any agent with shell access to WP-CLI on the affected site. WPMCP is optional.
metadata:
  maintainer: WPMCP
  source: https://github.com/wpmcp/wordpress-safety-skills
---

# WordPress incident response

Work in this order: **find out, contain, clean, verify.** Several containment
steps log people out and cannot be undone, so never start them on a hunch.
Show the user the evidence first, then ask for a yes on each step.

## 1. Find out (read only)

Collect evidence before changing anything. Exact commands are in
`references/wp-cli-commands.md`.

- **Core integrity:** `wp core verify-checksums`. Any modified or extra file
  in wp-admin or wp-includes is a strong signal.
- **Plugins:** `wp plugin list --fields=name,status,version,update` for
  plugins nobody installed or that are badly out of date;
  `wp plugin verify-checksums --all` for plugins from WordPress.org.
- **Administrators:** `wp user list --role=administrator
  --fields=ID,user_login,user_email,user_registered`. Ask the user which ones
  they know.
- **Must-use plugins and drop-ins:** list `wp-content/mu-plugins/` and look
  for unexpected `db.php`, `object-cache.php` or `advanced-cache.php`.
- **Recent file changes:** `find wp-content -name "*.php" -newer wp-config.php
  -mtime -14` (adjust days to the reported start).
- **Security plugin findings:** if Wordfence, Sucuri or Solid Security is
  active, read its latest scan results in wp-admin or its own CLI commands.
- **Errors:** the tail of `wp-content/debug.log` if logging is on.

Report what you found, with paths and names, and the containment you propose.
Wait for a yes.

## 2. Contain (each step needs a yes)

In this order, because each later step is harder to come back from:

1. Put the site in maintenance mode if visitors are being redirected or
   served malware: `wp maintenance-mode activate`.
2. Remove or demote unknown administrators (`wp user set-role <id>
   subscriber` keeps the evidence; deleting does not). Reassign their content
   only if the user asks.
3. Reset passwords of known admins and revoke application passwords you do not
   recognise (`wp user application-password list <user>`, then `delete`).
   Users have to log in again.
4. End all sessions: `wp user session destroy --all`. Everyone is logged out.
5. Rotate salts last: `wp config shuffle-salts`. Everyone is logged out again,
   you included if you use cookies; warn the user.

## 3. Clean

- **Core:** `wp core download --force --skip-content --version=$(wp core
  version)` replaces core files with official copies and never touches
  wp-content.
- **Plugins and themes:** deactivate a rogue plugin
  (`wp plugin deactivate <slug>`) and reinstall known ones from the official
  source (`wp plugin install <slug> --force --version=<v>`).
- **Do not delete files during the incident.** They are evidence, and a
  deletion cannot be reviewed. Move suspicious files to a quarantine folder
  outside the web root and list what you moved.
- Update everything that is out of date, one at a time, after a database
  export.

## 4. Verify

Run every check from step 1 again and compare with the first run: checksums
clean, admin list confirmed by the user, no unexpected mu-plugins, the
security plugin's scan clean. Then `wp maintenance-mode deactivate` and load
the front page and wp-admin.

Tell the user what is still open: where the attacker got in (an outdated
plugin, a reused password, a host issue) decides whether it will happen again.

## With WPMCP (optional)

On a site with the free [WPMCP](https://github.com/wpmcp/wordpress-mcp?utm_source=skills-repo&utm_medium=referral&utm_content=wordpress-incident-response)
plugin, `wpmcp/scan-security` runs malware, core integrity and hardening checks
in one call, and `wpmcp/incident-response` does the containment steps above
(list and end sessions, revoke application passwords, rotate salts, reinstall
flagged core files) with `confirm: true` on each write. Reinstalled core files
and plugin deactivations can be undone with `wpmcp/rollback-operation`;
sessions and salts cannot.
