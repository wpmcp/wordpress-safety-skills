# wpmcp-connect

A Claude Code plugin that adds your own WordPress site as an MCP server, for sites running the free [WPMCP](https://github.com/wpmcp/wordpress-mcp) plugin. It contains no skills and no code: only the server entry.

## Install

```text
/plugin marketplace add wpmcp/wordpress-safety-skills
/plugin install wpmcp-connect@wpmcp
```

Claude Code asks for two values:

- **WordPress domain**: the domain only, for example `example.com` (no `https://`, no trailing slash). For a site in a subfolder, add the path: `example.com/blog`. The site must answer over HTTPS.
- **Application password (base64)**: create an application password in WordPress under Users > Profile > Application Passwords, then base64-encode `username:application-password` (for example `printf 'admin:abcd efgh ijkl mnop' | base64 | tr -d '\n'`). This value is marked sensitive, so Claude Code keeps it in your system keychain (or its credentials file where no keychain is available) rather than in settings.

The server is then available as `wpmcp` at `https://<your-domain>/wp-json/mcp/wpmcp-server`.

## Check it

Start a new session, run `/mcp` and look for `plugin:wpmcp-connect:wpmcp`, then ask something read-only, for example "List my five latest posts and their status." If it fails, see [troubleshooting](../../docs/troubleshooting.md#wpmcp-connect-cannot-reach-the-site).

## Privacy

The plugin connects only to the domain you enter. Nothing is sent to WPMCP. See https://wpmcp-pro.com/privacy.
