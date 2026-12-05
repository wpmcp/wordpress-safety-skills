# Security policy

This repository holds instructions for coding agents, not running code. A security problem here is most often a skill that leads an agent to an unsafe action: exposing credentials, bypassing a permission, or making an irreversible change without warning.

## Reporting a problem

**Do not open a public issue.** Report it privately through a GitHub security advisory:

https://github.com/wpmcp/wordpress-safety-skills/security/advisories/new

Please include:

- The skill and the line or step involved
- The prompt, the agent and the client you used
- What the agent did, and what an attacker or a mistake could gain from it

You will get an acknowledgement, and a fix or an explanation. Please allow a reasonable window for a fix before you disclose publicly. Reporters are credited in the changelog unless they ask not to be.

## In scope

- A skill step that reads or prints secrets (password hashes, session tokens, application passwords, keys in `wp-config.php`)
- A skill step that routes around a permission refusal or widens access
- A command in a skill that is destructive or irreversible without the skill saying so and asking first
- The `wpmcp-connect` plugin's handling of the credential you enter

## Not in scope

- Vulnerabilities in the WPMCP plugin itself: report them at https://github.com/wpmcp/wordpress-mcp/security/advisories/new
- Vulnerabilities in WordPress core, WP-CLI, WooCommerce, other plugins or your agent: report them to those projects
- An agent ignoring a skill's instructions; that is an agent behaviour, though a clearer skill may help, so a normal issue is welcome

## Supported versions

Only the latest version on the `main` branch receives fixes.
