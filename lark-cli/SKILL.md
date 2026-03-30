---
name: lark-cli
description: "Interact with Feishu/Lark via lark-cli — the official CLI for Lark Open Platform. Use this skill whenever you need to: read or write Lark documents, send or search messages, manage calendar events, create or query tasks, search contacts, operate on spreadsheets/base/wiki/drive, send emails, or call any Lark Open Platform API from the command line. Also triggers when the user mentions feishu, lark, lark-cli, 飞书, or references Lark document/sheet/wiki URLs."
---

# lark-cli — Feishu/Lark CLI

Read and write Lark docs, messages, calendars, tasks, and 2500+ APIs from the terminal.

## Prerequisite

```bash
lark-cli auth status
```

If `tokenStatus` is not `valid`, see [references/auth.md](references/auth.md).

## Three-Layer Command System

**Always prefer shortcuts first** — they handle pagination, ID resolution, and formatting automatically.

| Layer | Syntax | When to use |
|---|---|---|
| **Shortcuts** (`+`) | `lark-cli calendar +agenda` | Default. Smart defaults, dedicated flags |
| **API commands** | `lark-cli calendar events list --params '{...}'` | When shortcuts don't cover your case |
| **Raw API** | `lark-cli api GET /open-apis/...` | Any of 2500+ endpoints |

**Critical:** shortcuts use dedicated flags (`--query`, `--max`); API commands use `--params` / `--data` JSON. Don't mix them.

## URL → Token

Lark URLs contain the token as the last path segment. `docs +fetch` accepts either form.

```
https://your-company.larkoffice.com/docx/AbCdEfGhIjKlMnOpQrStUvWxYz
                                       └─── token ───────────────┘
```

## Essential Commands

For detailed examples and output samples, see the per-domain references below.

### Documents

```bash
lark-cli docs +fetch --doc "<token_or_url>" --format pretty   # read as Markdown
lark-cli docs +update --doc "<token>" --mode append --markdown "## New\nContent"
```

7 update modes (append, overwrite, replace_range, replace_all, insert_before, insert_after, delete_range) with title/content locators. Details in [references/docs.md](references/docs.md).

### Calendar

```bash
lark-cli calendar +agenda                    # today's events
```

Create, freebusy, suggestion shortcuts available. See [references/calendar.md](references/calendar.md).

### Messages (IM)

```bash
lark-cli im +messages-send --chat-id "oc_xxx" --markdown "Hello"   # send (bot identity)
```

Full find-chat → find-user → send-message → search flow in [references/messaging.md](references/messaging.md).

### Tasks

```bash
lark-cli task +get-my-tasks --format pretty  # list my tasks
```

Create, complete, assign, comment shortcuts available. See [references/tasks.md](references/tasks.md).

### Contacts

```bash
lark-cli contact +search-user --query "张三" --format pretty   # returns open_id for other commands
```

### Other Domains

```bash
lark-cli sheets --help    # spreadsheets
lark-cli base --help      # bitable / multi-dimensional tables
lark-cli drive --help     # file upload/download
lark-cli mail --help      # email
lark-cli wiki --help      # knowledge base
```

Full domain reference in [references/domains.md](references/domains.md).

## Output Formats

| Format | Flag | Best for |
|---|---|---|
| JSON (default) | `--format json` | Agent parsing |
| Pretty/Table | `--format pretty` | Human reading |
| CSV | `--format csv` | Data export |

Pagination: `--page-all` auto-paginates. `--page-size N` / `--page-limit N` to constrain.

## Agent Patterns

**Read-Modify-Write:** `docs +fetch` → process content → `docs +update --mode replace_range --selection-by-title "## Section"` → `docs +fetch` to verify.

**Auth pre-check:** `lark-cli auth check --scope "calendar:calendar.event:read"` — errors tell you which scope to add.

**Runtime discovery:** `lark-cli schema calendar.events.get --format pretty` — full parameter/response schema at runtime. See [references/schema.md](references/schema.md).

**Dry run:** Add `--dry-run` to any mutation command to preview without executing.

## Common Pitfalls

1. **Shortcut flags vs `--params`** — mixing causes `unknown flag`. Check `--help`.
2. **Pagination naming varies** — `--page-size` vs `--max` depending on the command.
3. **Scope gaps** — errors are clear with `missing required scope(s): xxx` and fix instructions.

Full list in [references/gotchas.md](references/gotchas.md).
