# Troubleshooting

[Back to the README](../README.md)

## The agent does not seem to use the skills

- **Start a new session.** Most agents read the list of skills when a session starts.
- **Check where they were installed.** `npx skills list` shows installed skills and the agents they are linked to. Claude Code project skills live in `.claude/skills/`; Codex, Cursor, Copilot and most others read `.agents/skills/`. A project install only applies when the agent runs in that project folder; use `-g` to install for your user (Codex and Cursor then read `~/.agents/skills/`, Claude Code reads `~/.claude/skills/`).
- **Name the skill.** Agents pick a skill when your request matches its description. If yours is phrased differently, say "Use wordpress-safe-changes for this."
- **Claude Code plugin:** run `/plugin` and check that `wordpress-safety@wpmcp` is installed and enabled.

## `npx skills add` fails

- **"No skills found":** check the spelling `wpmcp/wordpress-safety-skills`, and that you can reach GitHub from that machine.
- **Node.js errors:** update Node.js; the CLI declares Node.js 22.20 or newer. Or use the [manual install](installation.md#manual-install-no-nodejs).
- **Rate limits from GitHub:** set `GITHUB_TOKEN` (or `GH_TOKEN`) in the environment and try again.
- **Permission errors:** you need write access to the target folder. For a global install, check your home folder's agent directories.

## `/plugin marketplace add` or `/plugin install` fails

- Update Claude Code to a current release; plugin marketplaces need a recent version.
- The marketplace name is `wpmcp`, so the install id is `wordpress-safety@wpmcp` (not `@wordpress-safety-skills`).
- `claude plugin marketplace list` shows whether the marketplace was added. `claude plugin marketplace update wpmcp` refreshes it.

## The agent cannot run `wp`

The skills assume WP-CLI or REST access to the site. Check that `wp --info` works in the agent's shell and that `wp option get siteurl` returns the site you expect. For a remote site, run WP-CLI over SSH (`wp --ssh=user@host/path/to/site ...`) or use the REST API with an application password.

## `wp wc` commands fail

- `wp wc` commands need `--user=<id or login>` of a user who can manage WooCommerce.
- `wp wc` is part of WooCommerce; it is only there when WooCommerce is active.

## wpmcp-connect cannot reach the site

- If you skipped the two questions at install, set them with `/plugin configure wpmcp-connect@wpmcp` inside Claude Code.
- Enter the domain only (`example.com`), without `https://` or a trailing slash.
- The site must answer over HTTPS; the plugin always connects to `https://<your-domain>`. A local site without SSL cannot connect.
- The value for the password is the base64 of `username:application-password`, not the application password itself: `printf 'admin:abcd efgh ijkl mnop' | base64 | tr -d '\n'` (the `tr` stops Linux `base64` from wrapping long values onto a second line).
- Check the REST API answers: `curl -s -o /dev/null -w "%{http_code}\n" https://<your-domain>/wp-json/` should print `200`. A 404 usually means plain permalinks or a plugin blocking the REST API. Then check WPMCP is active under Plugins.
- A site in a subfolder (`example.com/blog`) needs that path in the domain field.
- Some hosts strip the `Authorization` header, and some security plugins turn application passwords off. The check step on the plugin's **wpmcp > Connection** screen tests the sign-in.

## Cursor does not apply the rule

Check that the file is at `.cursor/rules/wordpress-live-site.mdc` in the project you opened, and start a new chat.

## Still stuck

Open an issue at [github.com/wpmcp/wordpress-safety-skills/issues](https://github.com/wpmcp/wordpress-safety-skills/issues) with your client, how you installed, and the exact error. For problems with the WPMCP plugin itself, use [github.com/wpmcp/wordpress-mcp/issues](https://github.com/wpmcp/wordpress-mcp/issues).
