# Installation

The skills are plain folders with a `SKILL.md` file each, in the [Agent Skills](https://agentskills.io) format. Any client that reads that format can use them. Pick the section for your client.

[Back to the README](../README.md)

## Before you start

- The skills tell the agent to use [WP-CLI](https://wp-cli.org) or the WordPress REST API. The agent needs one of them for the site it works on: a shell where `wp` runs against the site (local, over SSH, or with `wp --ssh=`), or REST access with an application password.
- The WooCommerce skill uses the WooCommerce CLI (`wp wc ...`), which ships with WooCommerce, or the WooCommerce REST API.
- `npx skills` needs a current Node.js (the CLI declares Node.js 22.20 or newer). Without Node.js, use the [manual install](#manual-install-no-nodejs).

## Any Agent Skills client (the skills CLI)

```bash
npx skills add wpmcp/wordpress-safety-skills
```

The [skills CLI](https://github.com/vercel-labs/skills) detects the agents on your machine, asks which ones to install for, and puts the six skills in each agent's skills folder in the current project. Agents that share `.agents/skills/` share one copy; others (Claude Code uses `.claude/skills/`) get a link to it.

Useful options:

| Goal | Command |
|---|---|
| See the skills without installing | `npx skills add wpmcp/wordpress-safety-skills --list` |
| One skill only | `npx skills add wpmcp/wordpress-safety-skills -s wordpress-safe-database` |
| One agent only | `npx skills add wpmcp/wordpress-safety-skills -a claude-code` |
| For your user, in every project | `npx skills add wpmcp/wordpress-safety-skills -g` |
| No prompts (all skills, detected agents) | `npx skills add wpmcp/wordpress-safety-skills -y` |
| Update later | `npx skills update` |
| Remove | `npx skills remove` |

Agent names for `-a` include `claude-code`, `codex`, `cursor`, `github-copilot`, `gemini-cli`, `windsurf` and `cline`. Run `npx skills add --help` for the full list.

## Claude Code

Either use the skills CLI above with `-a claude-code`, or the plugin marketplace in this repository:

```text
/plugin marketplace add wpmcp/wordpress-safety-skills
/plugin install wordpress-safety@wpmcp
```

From a terminal instead of inside a session:

```bash
claude plugin marketplace add wpmcp/wordpress-safety-skills
claude plugin install wordpress-safety@wpmcp
```

The marketplace is called `wpmcp` and holds two plugins:

| Plugin | What it adds |
|---|---|
| `wordpress-safety` | The six skills |
| `wpmcp-connect` | An MCP server entry for a site running the free WPMCP plugin. Optional; see [plugins/wpmcp-connect](../plugins/wpmcp-connect/README.md) |

Get updates with `claude plugin marketplace update wpmcp`, then `claude plugin update wordpress-safety@wpmcp`. Remove with `claude plugin uninstall wordpress-safety@wpmcp`.

Start a new session after installing, then check with `/plugin` (the skills appear under the plugin) or by asking "Which WordPress skills do you have?".

## Cursor

```bash
npx skills add wpmcp/wordpress-safety-skills -a cursor
```

The skills land in the project's `.agents/skills/` folder; with `-g` they go to `~/.agents/skills/`, which Cursor reads as user-level skills alongside `~/.cursor/skills/`. Cloud Agents only sync `~/.cursor/skills/`, so copy the skills there if you use Cloud Agents. For an always-on reminder in every chat, also copy the rule into your project:

```bash
mkdir -p .cursor/rules
curl -sL https://raw.githubusercontent.com/wpmcp/wordpress-safety-skills/main/rules/wordpress-live-site.mdc -o .cursor/rules/wordpress-live-site.mdc
```

The rule is short: confirm the site, read before writing, smallest write, restore instead of stacking fixes, warn before anything that cannot be undone. It points at the skills for the details.

## Codex

```bash
npx skills add wpmcp/wordpress-safety-skills -a codex
```

Codex reads skills from `.agents/skills/` in the project, or `~/.agents/skills/` for a global install (`-g`). If your site lives in a repository, also add the [AGENTS.md block](../README.md#agentsmd-block-for-codex-and-other-agents) so the core rules apply even when no skill is loaded.

## GitHub Copilot, Gemini CLI, Windsurf, Cline and others

```bash
npx skills add wpmcp/wordpress-safety-skills -a github-copilot
```

Replace `github-copilot` with your agent's name (`gemini-cli`, `windsurf`, `cline`, ...). Without `-a`, the CLI asks.

## Any agent that reads AGENTS.md

Agents that do not support skills but read `AGENTS.md` (or a similar instructions file) still get the core habits from the [AGENTS.md block](../README.md#agentsmd-block-for-codex-and-other-agents). It is five lines; the skills carry the detailed procedures.

## Manual install (no Node.js)

```bash
git clone https://github.com/wpmcp/wordpress-safety-skills.git
cp -R wordpress-safety-skills/skills/* .claude/skills/     # Claude Code, this project
cp -R wordpress-safety-skills/skills/* .agents/skills/     # Codex, Cursor, Copilot and others that read .agents/skills
```

Create the target folder first if it does not exist. Keep each skill's folder intact: two skills have a `references/` folder the `SKILL.md` points to.

## Check that it works

Ask your agent: "Before you change anything, which site are you on?" With `wordpress-safe-changes` loaded it should run `wp option get siteurl` (or read `/wp-json/`) and tell you the URL. If it answers from memory, see [troubleshooting](troubleshooting.md).
