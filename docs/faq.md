# FAQ

[Back to the README](../README.md)

## What is an Agent Skill?

A folder with a `SKILL.md` file: a short description that tells the agent when to use it, and instructions the agent follows when it does. The format is an open [specification](https://agentskills.io/specification) read by Claude Code, Codex, Cursor, GitHub Copilot, Gemini CLI and many other agents. Skills load only when a request matches, so six installed skills cost little context until one is needed.

## Do I need WPMCP?

No. Every skill works with WP-CLI or the WordPress REST API alone. Each skill ends with an optional "With WPMCP" section for sites that run the free WPMCP plugin, which adds snapshots and one-call undo. See [with-wpmcp.md](with-wpmcp.md).

## Do the skills run code on my site?

No. The skills are instructions; they contain no scripts. The agent runs the commands, through whatever access you gave it (a shell with WP-CLI, SSH, or REST). The skills make it run fewer and safer ones, and ask before the risky ones.

## Will the agent still make mistakes?

It can. The skills make every change small, checked and reversible, and make the agent say plainly when something cannot be undone. Keep a real backup of any site an agent works on, and use staging when you have it.

## Which skill does the agent pick?

The one whose description matches your request. "Raise prices by 5%" matches `woocommerce-catalog-and-orders`; "the site is slow" matches `wordpress-cache-and-speed`. Several can apply at once: `wordpress-safe-changes` underlies all writes. You can name a skill to force it.

## Does it work on multisite?

Yes. The database skill targets the right site's tables (`wp site list`, then `--url=`), and the other skills use WP-CLI commands that take `--url=` for a sub-site.

## Does it work with page builders like Elementor?

The block editing skill is for block editor (Gutenberg) content. Page builders store their layouts in their own formats; the general skills (safe changes, database, cache and speed) still apply to those sites.

## Can I use only some of the skills?

Yes: `npx skills add wpmcp/wordpress-safety-skills -s wordpress-safe-database` installs one. For more than one, list them after `-s`: `-s wordpress-safe-database wordpress-block-edits`.

## How do I update or remove them?

Skills CLI: `npx skills update`, `npx skills remove`. Claude Code plugin: `claude plugin marketplace update wpmcp` then `claude plugin update wordpress-safety@wpmcp`, and `claude plugin uninstall wordpress-safety@wpmcp` to remove. See [installation](installation.md).

## Is it free? What licence?

Free and open source under GPL-2.0-or-later. See [LICENSE](../LICENSE).

## Who maintains it?

The WPMCP team, at [github.com/wpmcp](https://github.com/wpmcp). Contributions are welcome: see [CONTRIBUTING.md](../CONTRIBUTING.md).
