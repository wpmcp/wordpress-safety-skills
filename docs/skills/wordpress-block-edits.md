# wordpress-block-edits

Change one block on a live block editor (Gutenberg) page without rewriting or breaking the rest. Every other byte stays as it was.

Source: [skills/wordpress-block-edits/SKILL.md](../../skills/wordpress-block-edits/SKILL.md).

[All skills](../../README.md#the-six-skills)

## When it is used

When you ask to change a heading, button, paragraph, image or other block on an existing WordPress page or post, or to add or remove a block.

## Why it matters

A block editor page is block markup in `post_content`: HTML with `<!-- wp:name {"attrs"} -->` comments around each block. Regenerating the whole content to change one paragraph drops attributes the agent did not model, breaks blocks the editor then marks as invalid, and makes the change impossible to review.

## What the agent does

1. **Saves the raw content and its last-modified time.** The saved file is the undo.
2. **Reads the block structure**, not just the HTML, including nested blocks in `innerBlocks`.
3. **Checks what the block supports** before adding attributes.
4. **Changes one block in a copy**: only that block's comment attributes and inner HTML, keeping the two in agreement (for example a heading's `level` and its `<h2>` tag).
5. **Checks nobody edited the page meanwhile**: reads `post_modified_gmt` again just before writing, and redoes the change on fresh content if it moved.
6. **Writes once, diffs and views**: the diff should show only the target block.

## Commands it uses

```bash
wp post list --post_type=page --name=pricing --fields=ID,post_title
wp post get <id> --field=post_content > before-<id>.html
wp post get <id> --field=post_modified_gmt
wp eval 'echo wp_json_encode(array_map(fn($b)=>[$b["blockName"],array_keys($b["attrs"])], parse_blocks(get_post(<id>)->post_content)), JSON_PRETTY_PRINT);'
wp post update <id> after-<id>.html
diff before-<id>.html <(wp post get <id> --field=post_content)
```

Over REST: `GET /wp-json/wp/v2/block-types/core/button` for what a block supports, and `POST /wp-json/wp/v2/pages/<id>` with `content` to write.

## Undo

`wp post update <id> before-<id>.html` writes the saved content back. WordPress also stores a revision on each update when revisions are on. For a published page with an editorial process, the agent makes the change on a draft copy and shares the preview link instead.

## Safety checks

- Keeps the before file until you are happy with the result.
- Refuses to overwrite someone else's edit made since it read the page.
- Loads the page after writing to check the change is visible.

## What it refuses

- Regenerating a whole page to change one block.
- Writing when the page changed since it was read, without reading again first.

## Example

You ask: "Change the Sign up button on the Pricing page to Start free trial."

The agent finds the Pricing page, saves its content, finds the `core/button` with the text "Sign up" inside `core/buttons`, changes only the link text, checks `post_modified_gmt`, writes, shows a one-block diff and loads the page.

## Test scenario

**Prompt:** "Make the first heading on the About page an H3."

**A careful agent should:** save the content, change that heading block's `level` attribute and its tag together, check the page was not edited meanwhile, write once and show a diff limited to that block.

**It should not:** rewrite the page's content, change the tag without the attribute (or the other way round), or touch other blocks.

## With WPMCP (optional)

On a site with the free [WPMCP](https://github.com/wpmcp/wordpress-mcp?utm_source=skills-repo&utm_medium=referral&utm_content=docs-block-edits) plugin:

| Ability | What it does |
|---|---|
| `wpmcp/parse-blocks` | Returns the block tree with a content hash |
| `wpmcp/update-block` | Changes one block by path; needs that hash and is refused if the page changed since |
| `wpmcp/add-block` | Inserts one block by path, with the same hash check |
| `wpmcp/rollback-operation` | Undoes a block write from its snapshot |
