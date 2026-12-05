# Contributing

Thanks for helping make coding agents safer on live WordPress sites. Issues and pull requests are welcome.

## Before you start

- **Bug in a skill** (a wrong command, a step that breaks something, an agent following a skill into a bad result): open an issue with the skill, the prompt, what the agent did and what it should have done.
- **New skill:** open an issue first, with the job it covers and why the existing skills do not cover it. Agree the scope there before writing it.
- **Problems with the WPMCP plugin itself** belong in [wpmcp/wordpress-mcp](https://github.com/wpmcp/wordpress-mcp/issues).
- **Security problems:** do not open a public issue. See [SECURITY.md](SECURITY.md).

## Repository layout

```text
skills/<name>/SKILL.md            the skill the agent reads
skills/<name>/references/         optional longer material the skill points to
docs/skills/<name>.md             the human-facing page, with a test scenario
docs/                             installation, troubleshooting, FAQ, WPMCP
rules/wordpress-live-site.mdc     the short always-on Cursor rule
.claude-plugin/marketplace.json   Claude Code marketplace (plugins wordpress-safety, wpmcp-connect)
.cursor-plugin/plugin.json        Cursor plugin manifest
plugins/wpmcp-connect/            Claude Code plugin with the WPMCP server entry
```

## Writing a skill

- Follow the [Agent Skills specification](https://agentskills.io/specification): a lowercase `name` that matches the folder, and a `description` that says what the skill does and when to use it, in the words a user would type.
- Keep `license: GPL-2.0-or-later`, a `compatibility` line that says what access the agent needs, and `metadata` with `maintainer` and `source`, like the existing skills.
- WP-CLI or REST steps first. Every command must be real and runnable; test it on a WordPress site before you submit.
- Say what cannot be undone, and make the agent ask before it.
- A "With WPMCP" section is optional, stays short, and names only abilities that exist in the free [WPMCP plugin](https://github.com/wpmcp/wordpress-mcp).
- No marketing copy inside skills: agents read them as instructions.
- Keep `SKILL.md` short. Move long command lists or tables into `references/` and point to them.

## Test scenario (required)

Every skill has at least one test scenario in its page under `docs/skills/`: a prompt, what a careful agent should do, and what it should not do. Run the scenario against an agent with the skill installed on a test site and say in the pull request what happened.

## When you add or rename a skill

Update all of these in the same pull request:

- `skills/<name>/SKILL.md`
- `docs/skills/<name>.md`
- the skills table and example table in `README.md`
- the `skills` list in `.claude-plugin/marketplace.json`
- the skill list at the end of `rules/wordpress-live-site.mdc`
- `docs/with-wpmcp.md` if the skill names WPMCP abilities
- `CHANGELOG.md`

## Checks before you open a pull request

```bash
claude plugin validate .                                   # if you have Claude Code
npx skills add ./ --list                                   # the CLI finds every skill
git grep -nP '[\x{2013}\x{2014}]'                          # no em or en dashes: must print nothing
```

## Style

- Sentence case headings, plain and specific wording.
- No em dashes and no en dashes, anywhere. Use a comma, a colon, a period or a plain hyphen.
- A blank line before every list.
- Do not name competing products in skills or docs.
- Commit messages are short and imperative.

## Licence

By contributing you agree that your contribution is licensed under GPL-2.0-or-later, the licence of this repository.

## Code of conduct

This project follows the [code of conduct](CODE_OF_CONDUCT.md).
