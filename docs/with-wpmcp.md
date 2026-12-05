# With WPMCP (optional)

The skills work with WP-CLI or the REST API alone. [WPMCP](https://github.com/wpmcp/wordpress-mcp?utm_source=skills-repo&utm_medium=referral&utm_content=docs-with-wpmcp) is a free, self-hosted GPL plugin that turns a WordPress site into an MCP server, so the agent works through named abilities instead of a shell. This page lists the abilities each skill names and how to connect.

[Back to the README](../README.md)

## What WPMCP adds to the skills

- A snapshot before each supported write.
- An automatic rollback when the check after a write fails.
- Undo of one change (`wpmcp/rollback-operation`) or a whole agent session (`wpmcp/rollback-session`) in one call. The free plugin keeps the last 20 changes individually reversible.
- Checks the skills ask the agent to do by hand, enforced by the plugin: for example block writes are refused when the page changed since the agent read it.

The skills' rules still apply. A snapshot restores data, not consequences: emails sent, sessions ended and caches purged stay that way.

## Abilities named in the skills

| Skill | Abilities |
|---|---|
| [wordpress-safe-changes](skills/wordpress-safe-changes.md) | `wpmcp/list-operations`, `wpmcp/rollback-operation`, `wpmcp/rollback-session` |
| [wordpress-safe-database](skills/wordpress-safe-database.md) | `wpmcp/list-tables`, `wpmcp/describe-table`, `wpmcp/query`, `wpmcp/insert-row`, `wpmcp/update-rows`, `wpmcp/delete-rows`, `wpmcp/trigger-backup`, `wpmcp/rollback-operation` |
| [wordpress-incident-response](skills/wordpress-incident-response.md) | `wpmcp/scan-security`, `wpmcp/incident-response`, `wpmcp/rollback-operation` |
| [woocommerce-catalog-and-orders](skills/woocommerce-catalog-and-orders.md) | `wpmcp/list-products`, `wpmcp/get-product`, `wpmcp/update-product`, `wpmcp/bulk-update-products`, `wpmcp/rollback-session`, `wpmcp/add-order-note`, `wpmcp/update-order-status` |
| [wordpress-block-edits](skills/wordpress-block-edits.md) | `wpmcp/parse-blocks`, `wpmcp/update-block`, `wpmcp/add-block`, `wpmcp/rollback-operation` |
| [wordpress-cache-and-speed](skills/wordpress-cache-and-speed.md) | `wpmcp/get-cache-status`, `wpmcp/clear-cache`, `wpmcp/get-rendered-html`, `wpmcp/analyze-performance`, `wpmcp/rollback-operation` |

All of these are in the free plugin. Database row writes (`wpmcp/insert-row`, `wpmcp/update-rows`, `wpmcp/delete-rows`) are off until the site owner enables them.

## Connect your site

1. Download the free plugin from [wpmcp-pro.com/download](https://wpmcp-pro.com/download?utm_source=skills-repo&utm_medium=referral&utm_content=docs-with-wpmcp) and upload it under Plugins > Add New > Upload Plugin. It needs WordPress 6.9 or newer and PHP 8.1 or newer.
2. Create an application password for a dedicated agent user under Users > Profile > Application Passwords, with the narrowest role that does the job.
3. Connect your client to `https://<your-domain>/wp-json/mcp/wpmcp-server`.

**Claude Code** can do step 3 from this repository's marketplace:

```text
/plugin marketplace add wpmcp/wordpress-safety-skills
/plugin install wpmcp-connect@wpmcp
```

It asks for your domain and the base64 of `username:application-password`, and adds the site as an MCP server named `wpmcp`. Details: [plugins/wpmcp-connect](../plugins/wpmcp-connect/README.md).

**Other clients** (Cursor, Codex, Claude Desktop, VS Code and more): the plugin's **wpmcp > Connection** screen in wp-admin fills in the configuration for the client you pick. Client-by-client steps are in the [plugin README](https://github.com/wpmcp/wordpress-mcp#readme) and at [wpmcp-pro.com/docs/connecting-clients](https://wpmcp-pro.com/docs/connecting-clients?utm_source=skills-repo&utm_medium=referral&utm_content=docs-with-wpmcp).

## More

- Product site and documentation: [wpmcp-pro.com](https://wpmcp-pro.com/?utm_source=skills-repo&utm_medium=referral&utm_content=docs-with-wpmcp)
- Free plugin source: [github.com/wpmcp/wordpress-mcp](https://github.com/wpmcp/wordpress-mcp)
