# Common Pitfalls

## Shortcuts vs API commands — different parameter styles

Shortcut commands (`+` prefix) use dedicated flags. API commands use `--params` / `--data` JSON. **Never mix them.**

```bash
# WRONG — shortcuts don't accept --params
lark-cli im +chat-search --params '{"query": "test"}'
# → Error: unknown flag: --params

# CORRECT — use the shortcut's own flag
lark-cli im +chat-search --query "test"

# API command style (if you need it)
lark-cli im chats search --params '{"query": "test"}'
```

## Pagination flag naming is inconsistent

Different shortcuts use different flag names for the same concept:

| Command | Page size flag | Notes |
|---|---|---|
| `im +chat-search` | `--page-size` | |
| `mail +triage` | `--max` | Not `--page-size` |
| `contact +search-user` | `--page-size` | |
| `docs +search` | `--page-size` | |

Always check `<command> --help` before assuming the flag name.

## Large result sets can overwhelm LLM context

`task +get-my-tasks` returned 115 tasks in testing. No default limit. For AI Agent use, always constrain output:

```bash
# Limit page size
lark-cli task +get-my-tasks --page-size 10

# Or use --page-limit with --page-all
lark-cli im +chat-search --query "test" --page-all --page-limit 2
```

## Scope errors are clear but frequent

Many features need specific scopes not included in default auth. The error is actionable:

```json
{
  "error": {
    "type": "missing_scope",
    "message": "missing required scope(s): mail:user_mailbox.message:readonly",
    "hint": "run `lark-cli auth login --scope \"mail:user_mailbox.message:readonly\"`"
  }
}
```

Use `--recommend` during initial login to get broad coverage, or pre-check with `lark-cli auth check --scope "x"`.

## Embedded objects in documents

`docs +fetch` renders most content as Markdown, but some elements use custom tags:

| Element | Rendered as |
|---|---|
| Embedded spreadsheet | `<sheet token="..."/>` |
| Quote block | `<quote-container>...</quote-container>` |
| Whiteboard | `<whiteboard .../>` |

To read an embedded sheet, extract the token and use `lark-cli sheets`.

## `--mode overwrite` is destructive

`docs +update --mode overwrite` replaces the **entire document**. Always use `--dry-run` first, or prefer `replace_range` / `append` for targeted edits.

## Identity mismatches

Some shortcuts require a specific identity:
- Sending messages (`im +messages-send`) → requires `--as bot`
- Searching messages (`im +messages-search`) → requires `--as user`

The error message specifies which identity is needed.

## Document token extraction

Lark URLs contain the document token after the last `/` path segment:

```
https://your-company.larkoffice.com/docx/AbCdEfGhIjKlMnOpQrStUvWxYz
                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^
                                       This is the token
```

`docs +fetch` accepts either the full URL or just the token.
