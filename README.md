<div align="center">

<img src="assets/logo.svg" width="96" alt="WPMCP logo">

# WordPress safety skills for coding agents

Teach Claude Code, Codex, Cursor or Copilot to change a live WordPress site the way a careful developer would: read first, change one thing, check it, and know how to undo it.

Maintained by the [WPMCP](https://github.com/wpmcp/wordpress-mcp) team. GPL. Works with WP-CLI alone; WPMCP is optional.

[![skills.sh](https://skills.sh/b/wpmcp/wordpress-safety-skills)](https://skills.sh/wpmcp/wordpress-safety-skills) [![License: GPL v2+](https://img.shields.io/badge/license-GPL--2.0--or--later-blue.svg)](LICENSE)

</div>

## Install

Any agent that reads [Agent Skills](https://agentskills.io) (Claude Code, Codex, Cursor, GitHub Copilot, Gemini CLI, Windsurf, Cline and others):

```bash
npx skills add wpmcp/wordpress-safety-skills
```

Claude Code plugin marketplace:

```text
/plugin marketplace add wpmcp/wordpress-safety-skills
/plugin install wordpress-safety@wpmcp
```

One skill only, or one agent only:

```bash
npx skills add wpmcp/wordpress-safety-skills -s wordpress-safe-database
npx skills add wpmcp/wordpress-safety-skills -a codex
npx skills add wpmcp/wordpress-safety-skills --list
```

## The skills

| Skill | Use it when | What it teaches |
|---|---|---|
| [`wordpress-safe-changes`](skills/wordpress-safe-changes/SKILL.md) | Any write to a live site: posts, pages, options, users, themes, plugins | Read, smallest write, read back, undo; how to undo without a plugin; what cannot be undone |
| [`wordpress-safe-database`](skills/wordpress-safe-database/SKILL.md) | SQL, `wp db query`, reports, cleanup of a plugin's table | Inspect the prefix and columns, bounded reads, no credential columns, SELECT before a tight WHERE, backup first, no schema changes |
| [`wordpress-incident-response`](skills/wordpress-incident-response/SKILL.md) | Malware, security plugin warnings, unknown admins, spam pages | Find out, contain, clean, verify, with evidence before every step and the WP-CLI commands for each |
| [`woocommerce-catalog-and-orders`](skills/woocommerce-catalog-and-orders/SKILL.md) | Prices, stock, variations, coupons, order lookups and status changes | WooCommerce commands instead of post meta, bulk price changes you can reverse, orders as financial records |
| [`wordpress-block-edits`](skills/wordpress-block-edits/SKILL.md) | Changing a heading, button or paragraph on a block editor page | Change one block and leave every other byte as it was; check nobody edited the page since you read it |
| [`wordpress-cache-and-speed`](skills/wordpress-cache-and-speed/SKILL.md) | "My change is not showing", "the site is slow" | Find the cache layers, clear the narrowest one once, measure before and after each change |

## Try it

After installing, ask your agent things like:

- "Raise every product in the Hoodies category by 5%."
- "Wordfence says there are critical issues. What is going on?"
- "Change the Sign up button on the Pricing page to Start free trial."
- "I updated the About page an hour ago and the site still shows the old text."

## Without and with the skills

| Without | With |
|---|---|
| The agent regenerates the whole `post_content` to change one button, and the editor flags other blocks as invalid | It changes the one block, diffs before and after, and keeps the old content to put back |
| `UPDATE wp_postmeta SET meta_value = ... WHERE meta_key = '_price'`, and the shop sorts by the old price | `wp wc product update` per product, the old prices saved to a file, each one read back |
| Salts rotated and users deleted on a hunch, losing the evidence | Checksums, admin list and recent files first; containment one step at a time, each with a yes |

## For Codex and other agents: an AGENTS.md block

If you keep your site in a repository, paste this into its `AGENTS.md`:

```markdown
## Working on the live WordPress site

- Confirm the site URL before any write (`wp option get siteurl`); use staging when it exists.
- Read before you write and keep the before value; change one thing at a time and read it back.
- Restore the before value instead of stacking fixes.
- Say before you do it when an action cannot be undone (emails, order status changes, cache purges, sessions, deletes).
- Use WP-CLI or REST for posts, meta, options, users and products, not raw SQL.
```

Cursor users also get [`rules/wordpress-live-site.mdc`](rules/wordpress-live-site.mdc), a short always-on rule that points at the skills.

## Do it live, with undo

The skills work on their own. If you want the agent to work over MCP instead of a shell, [WPMCP](https://github.com/wpmcp/wordpress-mcp?utm_source=skills-repo&utm_medium=referral&utm_content=readme) is a free, self-hosted GPL plugin that turns your WordPress site into an MCP server: it takes a snapshot before each supported write, rolls a write back on its own when the check after it fails, and undoes one change or a whole agent session in one call. Each skill ends with a short "With WPMCP" section naming the matching abilities.

Claude Code users with WPMCP on their site can add it from this marketplace:

```text
/plugin install wpmcp-connect@wpmcp
```

It asks for your domain and an application password (stored in your system keychain) and adds the site as an MCP server. See [`plugins/wpmcp-connect`](plugins/wpmcp-connect/README.md).

## Contributing

- Open an issue before a new skill, with the job it covers and why existing skills do not.
- Each skill needs one test scenario: a prompt, and what a careful agent should and should not do.
- WP-CLI or REST steps first. A "With WPMCP" section is optional and stays short.
- No marketing copy inside skills: agents read them as instructions.
- Skills follow the [Agent Skills specification](https://agentskills.io/specification): lowercase `name` matching the folder, a `description` that says what and when.

## License

GPL-2.0-or-later. See [LICENSE](LICENSE).
