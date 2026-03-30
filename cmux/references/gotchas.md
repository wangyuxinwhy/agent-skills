# cmux Common Pitfalls

Common mistakes when orchestrating agents with cmux. For full command syntax, run `cmux --help` and `cmux <command> --help`.

## Cross-workspace operations require explicit `--workspace`

When operating on a surface not in the current workspace, you must include `--workspace`, otherwise you get `not_found`:

```bash
# Wrong — currently in workspace:1, targeting surface in workspace:2
cmux rename-tab --surface surface:5 "Worker"
# → Error: not_found: Tab not found

# Correct
cmux rename-tab --workspace workspace:2 --surface surface:5 "Worker"
```

Same applies to `new-split`, `close-surface`, `read-screen`, `send`, etc.

## `new-split` output needs `--json` for parsing

Default `new-split` output is human-readable. Use `cmux --json new-split ...` for structured output:

```json
{
  "surface_ref": "surface:5",
  "pane_ref": "pane:5",
  "workspace_ref": "workspace:1"
}
```

Never hardcode surface numbers (e.g., assuming "new pane is always surface:3"). Numbers depend on existing state.

## Cannot close the last surface in a workspace

```bash
cmux close-surface --surface surface:5
# → Error: invalid_state: Cannot close the last surface
```

To close an entire workspace, use `cmux close-workspace --workspace <ref>`.

## `send` text needs `\n` to execute

`cmux send` only types text — it doesn't press Enter automatically:

```bash
# Won't execute — text sits on the input line
cmux send --surface surface:5 "ls"

# Will execute
cmux send --surface surface:5 "ls\n"
```

## Multi-line `send` to interactive agents won't auto-submit

When sending multi-line text (shell string with literal newlines) to an interactive agent (Claude Code, Codex, etc.), the newlines become line breaks inside the agent's input area — they don't trigger submission. The trailing `\n` escape also gets absorbed as another line break.

```bash
# BUG: text appears in input but is never submitted
cmux send --surface surface:5 "Line one.
Line two.
Line three.\n"

# FIX: send text, then submit with send-key
cmux send --surface surface:5 "Line one.
Line two.
Line three."
cmux send-key --surface surface:5 enter
```

This is the most common issue when orchestrating agents with multi-line prompts. Single-line commands with `\n` work fine.

## `read-screen` only reads the visible area

By default, only returns lines currently visible on screen. For more history:

```bash
cmux read-screen --surface <ref> --scrollback --lines 200
```

## Splitting in an already crowded workspace

Check state first with `cmux tree --all`. If a workspace already has many panes, create a separate workspace for new tasks:

```bash
cmux new-workspace --cwd ~/project
```

## `wait-for` default timeout is only 30 seconds

For agent tasks that take longer, always set an appropriate timeout:

```bash
# Default 30 seconds — not enough for most agent tasks
cmux wait-for task-done

# Set 5-minute timeout
cmux wait-for task-done --timeout 300
```

## Sending to surfaces you didn't create

This is the most dangerous operation — the user may be typing in that pane. Only send to surfaces you created via `new-split` or `new-workspace`, and always use the ref returned at creation time.

## Permission-bypass flags

Each agent CLI has a flag to bypass permission checks (`claude --dangerously-skip-permissions`, `codex --full-auto`, `coco -y`, etc.). Worker agents running autonomously need these flags, otherwise they block waiting for user approval. Only use in panes you created and control, and inform the user that workers are running without permission checks.

## Error Recovery

- **Worker hangs**: `cmux read-screen --surface <ref> --lines 10` to check state. If unresponsive, `cmux send-key --surface <ref> ctrl-c` to interrupt, then retry with a revised prompt.
- **Empty `read-screen`**: Agent may still be initializing (especially right after launch). Wait a few seconds and retry. `cmux surface-health` can check if the surface is still alive.
- **Stale surface ref**: If a pane was closed unexpectedly, run `cmux tree --all` to rediscover the current topology before continuing.
