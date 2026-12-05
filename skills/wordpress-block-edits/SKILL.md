---
name: wordpress-block-edits
description: Change one block on a live block editor (Gutenberg) page without rewriting or breaking the rest. Use when the user asks to change a heading, button, paragraph, image or other block on an existing WordPress page or post, or to add or remove a block.
license: GPL-2.0-or-later
compatibility: Any agent with WP-CLI (wp post get, wp post update, wp eval) or the WordPress REST API. WPMCP is optional.
metadata:
  maintainer: WPMCP
  source: https://github.com/wpmcp/wordpress-safety-skills
---

# Editing one block on a live page

A block editor page is block markup in `post_content`: HTML with
`<!-- wp:name {"attrs"} -->` comments around each block. Regenerating the whole
content to change one paragraph drops attributes you did not model, breaks
blocks the editor then marks as "invalid", and makes the change impossible to
review. Change one block and leave every other byte as it was.

## Orient first

1. Read the raw content and its last-modified time:
   `wp post get <id> --field=post_content > before-<id>.html` and
   `wp post get <id> --field=post_modified_gmt`. Keep the file; it is your undo.
2. See the structure, not just the HTML:
   `wp eval 'echo wp_json_encode(array_map(fn($b)=>[$b["blockName"],array_keys($b["attrs"])], parse_blocks(get_post(<id>)->post_content)), JSON_PRETTY_PRINT);'`
   Nested blocks sit in `innerBlocks`; a button lives inside `core/buttons`.
3. Before you add attributes, check what the block supports (its
   `block.json`, or the block type over REST:
   `GET /wp-json/wp/v2/block-types/core/button`).

## Change one block

1. Make the change in a copy of the content, touching only the target block's
   comment attributes and inner HTML. Keep the comment JSON and the HTML in
   agreement (for example a heading's `level` attribute and its `<h2>` tag).
2. Just before writing, read `post_modified_gmt` again. If it changed since
   step 1, someone else edited the page: read again and redo your change on
   the new content. Do not overwrite their work.
3. Write the full new content back once:
   `wp post update <id> after-<id>.html` (WP-CLI reads the file as content) or
   `POST /wp-json/wp/v2/pages/<id>` with `content`.
4. Read back and diff: `diff before-<id>.html <(wp post get <id>
   --field=post_content)` should show only your block.
5. Load the page and check the result is visible.

## Worked example

"Change the Sign up button on the Pricing page to Start free trial."

1. Find the page (`wp post list --post_type=page --name=pricing
   --fields=ID,post_title`), save its content.
2. Find `<!-- wp:button` with the text "Sign up" inside `core/buttons`.
3. Change only the link text inside that button's `<a>`.
4. Check `post_modified_gmt`, write, diff, view.

## Undo

Write `before-<id>.html` back with `wp post update <id> before-<id>.html`.
WordPress also stores a revision on each update if revisions are on. For a
published page with an editorial process, make the change on a draft copy and
share the preview link instead.

## With WPMCP (optional)

On a site with the free [WPMCP](https://github.com/wpmcp/wordpress-mcp?utm_source=skills-repo&utm_medium=referral&utm_content=wordpress-block-edits)
plugin, `wpmcp/parse-blocks` returns the block tree with a content hash, and
`wpmcp/update-block` or `wpmcp/add-block` change one block by path. Each write
needs that hash and is refused if the page changed since the agent read it, so
the check in step 2 is enforced. Block writes are snapshotted and undone with
`wpmcp/rollback-operation`.
