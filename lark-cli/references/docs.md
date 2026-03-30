# Document Collaboration

Detailed command examples and real output samples for document operations.

## Read

```bash
lark-cli docs +fetch --doc "AbCdEfGhIjKlMnOpQrStUvWxYz" --format pretty
```

Returns full document as Lark-flavored Markdown. Embedded sheets render as `<sheet token="..."/>` (read with `lark-cli sheets`); quote blocks as `<quote-container>`.

## Write / Update

All writes go through `docs +update`. Seven modes:

| Mode | Usage |
|---|---|
| `append` | Add to end of document |
| `overwrite` | Replace entire document (**destructive — use `--dry-run` first**) |
| `replace_range` | Replace a section matched by locator |
| `replace_all` | Find-and-replace across entire document |
| `insert_before` | Insert before matched section |
| `insert_after` | Insert after matched section |
| `delete_range` | Delete matched section |

**Locators** (for modes that target a section):
- `--selection-by-title "## Heading"` — selects heading and all content until next same-level or higher heading
- `--selection-with-ellipsis "start text...end text"` — selects by content range

```bash
# Append
lark-cli docs +update --doc "<token>" --mode append \
  --markdown "## New Section\nContent here.\n- Item 1\n- Item 2"

# Replace a section
lark-cli docs +update --doc "<token>" --mode replace_range \
  --selection-by-title "## Target Section" \
  --markdown "## Target Section\nUpdated content."

# Delete a section
lark-cli docs +update --doc "<token>" --mode delete_range \
  --selection-by-title "## Section to Remove"

# Insert after
lark-cli docs +update --doc "<token>" --mode insert_after \
  --selection-by-title "## After This" \
  --markdown "## Inserted Section\nNew content."
```

## Example: Append and Verify

```bash
$ lark-cli docs +update --doc "AbCdEfGhIjKlMnOpQrStUvWxYz" --mode append \
    --markdown '## Test Section\nAdded by AI Agent.'
```
```json
{
  "ok": true,
  "data": {
    "doc_id": "AbCdEfGhIjKlMnOpQrStUvWxYz",
    "message": "文档更新成功（append模式）",
    "mode": "append",
    "success": true
  }
}
```

## Example: Delete by Title

```bash
$ lark-cli docs +update --doc "AbCdEfGhIjKlMnOpQrStUvWxYz" --mode delete_range \
    --selection-by-title '## Test Section'
```
```json
{
  "ok": true,
  "data": {
    "message": "文档更新成功（delete_range模式）",
    "mode": "delete_range",
    "success": true
  }
}
```

## Search Documents

```bash
lark-cli docs +search --query "keyword" --page-size 5 --format pretty
```

Requires scope `search:docs:read`.
