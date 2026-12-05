<div align="center">

<img src="assets/logo.svg" width="96" alt="WPMCP logo">

# WordPress safety skills for coding agents

Six Agent Skills that teach Claude Code, Codex, Cursor, GitHub Copilot and other coding agents to change a live WordPress or WooCommerce site the way a careful developer would: read first, change one thing, check it, and know how to undo it.

Works with WP-CLI or the REST API alone. [WPMCP](#optional-do-it-live-with-undo-wpmcp) is optional.

[![skills.sh](https://skills.sh/b/wpmcp/wordpress-safety-skills)](https://skills.sh/wpmcp/wordpress-safety-skills/wordpress-safe-changes) [![License: GPL v2+](https://img.shields.io/badge/license-GPL--2.0--or--later-blue.svg)](LICENSE)

</div>

## Who it is for

Developers, agencies and site owners who let a coding agent work on a real WordPress site: editing pages, changing WooCommerce prices, cleaning up after a hack, chasing a stale cache or running SQL. The skills do not add features to WordPress. They change how the agent behaves while it works.

## Install

| Client | One line |
|---|---|
| Any Agent Skills client (Claude Code, Codex, Cursor, Copilot, Gemini CLI, Windsurf, Cline and more) | `npx skills add wpmcp/wordpress-safety-skills` |
| Claude Code plugin marketplace | `/plugin marketplace add wpmcp/wordpress-safety-skills` then `/plugin install wordpress-safety@wpmcp` |
| Cursor | `npx skills add wpmcp/wordpress-safety-skills -a cursor`, plus [`rules/wordpress-live-site.mdc`](rules/wordpress-live-site.mdc) copied into `.cursor/rules/` |
| Codex | `npx skills add wpmcp/wordpress-safety-skills -a codex`, plus the [AGENTS.md block](#agentsmd-block-for-codex-and-other-agents) below |
| Any agent that reads `AGENTS.md` only | Paste the [AGENTS.md block](#agentsmd-block-for-codex-and-other-agents) into your repository |

Pick one skill with `-s <skill-name>`, install for your user instead of the project with `-g`, and see the list without installing with `--list`. Full steps, manual install and updating: [docs/installation.md](docs/installation.md).

## The six skills

| Skill | Use it when | What it teaches |
|---|---|---|
| [`wordpress-safe-changes`](docs/skills/wordpress-safe-changes.md) | Any write to a live site: posts, pages, options, users, themes, plugins | Read, smallest write, read back, undo; how to undo without a plugin; what cannot be undone |
| [`wordpress-safe-database`](docs/skills/wordpress-safe-database.md) | SQL, `wp db query`, reports, cleanup of a plugin's table | Check the prefix and columns, bounded reads, no credential columns, SELECT before a tight WHERE, backup first, no schema changes |
| [`wordpress-incident-response`](docs/skills/wordpress-incident-response.md) | Malware, security plugin warnings, unknown admins, spam pages | Find out, contain, clean, verify, with evidence before every step and the WP-CLI commands for each |
| [`woocommerce-catalog-and-orders`](docs/skills/woocommerce-catalog-and-orders.md) | Prices, stock, variations, coupons, order lookups and status changes | WooCommerce commands instead of post meta, bulk price changes you can reverse, orders as financial records |
| [`wordpress-block-edits`](docs/skills/wordpress-block-edits.md) | Changing a heading, button or paragraph on a block editor page | Change one block and leave every other byte as it was; check nobody edited the page since you read it |
| [`wordpress-cache-and-speed`](docs/skills/wordpress-cache-and-speed.md) | "My change is not showing", "the site is slow" | Find the cache layers, clear the narrowest one once, measure before and after each change |

Agents load a skill on their own when a request matches its description. You can also name it: "Use wordpress-safe-database for this."

## Example prompts and what the agent does

| Skill | You ask | With the skill, the agent |
|---|---|---|
| `wordpress-safe-changes` | "Change the site tagline to Fresh bread daily." | Runs `wp option get siteurl` and says which site it is on, reads and saves the current `blogdescription`, writes the new value with `wp option update`, reads it back, and tells you the one command that puts the old text back |
| `wordpress-safe-database` | "Delete the orphaned rows in our booking plugin's table." | Finds the real table prefix, runs `DESCRIBE` on the table, shows you the matching rows and their count, exports that table with `wp db export --tables=`, waits for your yes, deletes with a WHERE that matches the count it showed, and reads the count back |
| `wordpress-incident-response` | "Wordfence says there are critical issues. What is going on?" | Collects evidence first (core checksums, admin list, recent PHP files, mu-plugins), reports what it found with paths, then proposes containment one step at a time and asks before each one, warning which steps log everyone out |
| `woocommerce-catalog-and-orders` | "Raise every product in the Hoodies category by 5%." | Lists the products and current prices, shows you the new prices for approval, saves the old ones to a file, updates one product with `wp wc product update` and reads it back, then the rest in small groups |
| `wordpress-block-edits` | "Change the Sign up button on the Pricing page to Start free trial." | Saves the page's raw content, finds the one `core/button` block, changes only its link text, checks the page was not edited meanwhile, writes, and shows a diff that touches only that block |
| `wordpress-cache-and-speed` | "I updated the About page an hour ago and the site still shows the old text." | Reads the change back from the database, fetches the page with and without a cache-busting query, finds which cache layer holds the old copy, clears only that one once, and tells you where to purge if it sits outside WordPress |

Each skill page in [docs/skills](docs/skills) has the steps, commands, safety checks and what the skill refuses to do.

## AGENTS.md block for Codex and other agents

If you keep your site in a repository, paste this into its `AGENTS.md`:

```markdown
## Working on the live WordPress site

- Confirm the site URL before any write (`wp option get siteurl`); use staging when it exists.
- Read before you write and keep the before value; change one thing at a time and read it back.
- Restore the before value instead of stacking fixes.
- Say before you do it when an action cannot be undone (emails, order status changes, cache purges, sessions, deletes).
- Use WP-CLI or REST for posts, meta, options, users and products, not raw SQL.
```

## Optional: do it live, with undo (WPMCP)

The skills work on their own. If you would rather have the agent work over MCP than a shell, [WPMCP](https://github.com/wpmcp/wordpress-mcp?utm_source=skills-repo&utm_medium=referral&utm_content=readme) is a free, self-hosted GPL plugin that turns your WordPress site into an MCP server. It takes a snapshot before each supported write, rolls a write back on its own when the check after it fails, and undoes one change or a whole agent session in one call. Each skill ends with a short "With WPMCP" section that names the matching abilities; [docs/with-wpmcp.md](docs/with-wpmcp.md) lists them all.

Claude Code users with WPMCP on their site can connect it from this marketplace:

```text
/plugin install wpmcp-connect@wpmcp
```

It asks for your domain and an application password (stored as a sensitive value) and adds the site as an MCP server. See [`plugins/wpmcp-connect`](plugins/wpmcp-connect/README.md). Product site and documentation: [wpmcp-pro.com](https://wpmcp-pro.com/?utm_source=skills-repo&utm_medium=referral&utm_content=readme).

## Documentation

- [Installation per client](docs/installation.md)
- Skills: [safe changes](docs/skills/wordpress-safe-changes.md), [database](docs/skills/wordpress-safe-database.md), [incident response](docs/skills/wordpress-incident-response.md), [WooCommerce](docs/skills/woocommerce-catalog-and-orders.md), [block edits](docs/skills/wordpress-block-edits.md), [cache and speed](docs/skills/wordpress-cache-and-speed.md)
- [With WPMCP (optional)](docs/with-wpmcp.md)
- [Troubleshooting](docs/troubleshooting.md)
- [FAQ](docs/faq.md)
- [Changelog](CHANGELOG.md)

## Contributing

Issues and pull requests are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first: new skills start as an issue, and every skill has a test scenario. This project follows a [code of conduct](CODE_OF_CONDUCT.md). Report security problems privately as described in [SECURITY.md](SECURITY.md).

## License

GPL-2.0-or-later. See [LICENSE](LICENSE).
