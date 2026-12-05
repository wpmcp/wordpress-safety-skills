# Changelog

All notable changes to this repository. Versions match the `version` of the `wordpress-safety` plugin in `.claude-plugin/marketplace.json`.

## Unreleased

### Changed

- Docs: Cursor reads global installs from `~/.agents/skills/` (Cloud Agents sync only `~/.cursor/skills/`); `wpmcp-connect` needs HTTPS, shows in `/mcp` as `plugin:wpmcp-connect:wpmcp`, and the base64 example no longer wraps on Linux; the code of conduct lists an email for reports.

## 1.0.1 - 2026-12-06

### Added

- Documentation: a page per skill under `docs/skills/` with steps, commands, safety checks, what the skill refuses, an example and a test scenario; installation per client; troubleshooting; FAQ; a WPMCP page listing the abilities each skill names.
- `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, issue templates and a pull request template for this repository.

### Changed

- README: install line per client, example prompt and outcome per skill, documentation index.
- `wordpress-safe-database`: the WPMCP section now names the row write abilities (`wpmcp/insert-row`, `wpmcp/update-rows`, `wpmcp/delete-rows`), says they are off until the site owner enables them, and that `wpmcp/query` is read-only.
- `wpmcp-connect`: the domain field accepts a subfolder path (`example.com/blog`); the README explains how to check the connection.

## 1.0.0 - 2026-12-06

### Added

- Six skills: `wordpress-safe-changes`, `wordpress-safe-database`, `wordpress-incident-response`, `woocommerce-catalog-and-orders`, `wordpress-block-edits`, `wordpress-cache-and-speed`.
- Claude Code marketplace `wpmcp` with the plugins `wordpress-safety` (the six skills) and `wpmcp-connect` (an MCP server entry for sites running WPMCP).
- Cursor plugin manifest and the always-on rule `rules/wordpress-live-site.mdc`.
- An `AGENTS.md` block for Codex and other agents.
