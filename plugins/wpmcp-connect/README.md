# wpmcp-connect

A Claude Code plugin that adds your own WordPress site as an MCP server, for sites running the free [WPMCP](https://github.com/wpmcp/wordpress-mcp) plugin. It contains no skills and no code: only the server entry.

## Install

```text
/plugin marketplace add wpmcp/wordpress-safety-skills
/plugin install wpmcp-connect@wpmcp
```

Claude Code asks for two values:

- **WordPress domain**: the domain only, for example `example.com` (no `https://`). A site in a subfolder needs the URL edited after install.
- **Application password (base64)**: create an application password in WordPress under Users > Profile > Application Passwords, then base64-encode `username:application-password` (for example `printf 'admin:abcd efgh ijkl mnop' | base64`). This value is marked sensitive and is kept in your system keychain.

The server is then available as `wpmcp` at `https://<your-domain>/wp-json/mcp/wpmcp-server`.

## Privacy

The plugin connects only to the domain you enter. Nothing is sent to WPMCP. See https://wpmcp-pro.com/privacy.
