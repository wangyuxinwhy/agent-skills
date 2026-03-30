# Agent Launcher Reference

cmux is agent-framework-agnostic. Below are the common agent CLIs and how to launch them in cmux panes.

For full parameters of each CLI, run `<agent> --help`.

## Claude Code (`claude`)

```bash
# Interactive mode (recommended)
cmux send --surface <ref> 'claude --dangerously-skip-permissions\n'

# Non-interactive mode
cmux send --surface <ref> 'claude -p "your prompt" 2>&1 | tee /tmp/result.txt\n'

# Specify model
cmux send --surface <ref> 'claude --dangerously-skip-permissions --model sonnet\n'
```

- `--dangerously-skip-permissions` — bypass all permission prompts, allowing autonomous file and command operations
- `-p` / `--print` — non-interactive mode, prints response and exits
- cmux integration: `cmux claude-teams [claude-args...]`

**Sending prompts to interactive mode:** `cmux send` with a trailing `\n` works for single-line prompts. For multi-line prompts, the shell's literal newlines become line breaks inside the input area rather than a submit action. Use `cmux send-key enter` after `cmux send` to submit:

```bash
# Single-line — trailing \n submits
cmux send --surface <ref> 'Do something simple\n'

# Multi-line — send text, then submit separately
cmux send --surface <ref> "Research this topic.
Write results to /tmp/output.md.
Signal when done: cmux wait-for -S done"
cmux send-key --surface <ref> enter
```

This applies to all agent CLIs with multi-line input (Claude Code, Codex, etc.).

## Codex (`codex`)

```bash
# Interactive mode (recommended)
cmux send --surface <ref> 'codex --full-auto\n'

# Non-interactive mode
cmux send --surface <ref> 'codex exec "your prompt" 2>&1 | tee /tmp/result.txt\n'

# Specify model
cmux send --surface <ref> 'codex --full-auto -m o3\n'
```

- `--full-auto` — low-friction automatic execution (auto-approve + workspace-write sandbox)
- `--dangerously-bypass-approvals-and-sandbox` — fully bypass approvals and sandbox (more aggressive)
- `exec` — non-interactive execution subcommand
- cmux integration: `cmux codex install-hooks` (install cmux hooks)

## Coco (`coco`)

```bash
# Interactive mode (recommended)
cmux send --surface <ref> 'coco -y\n'

# Non-interactive mode
cmux send --surface <ref> 'coco -p "your prompt" 2>&1 | tee /tmp/result.txt\n'
```

- `-y` / `--yolo` — bypass tool permission checks
- `-p` / `--print` — non-interactive mode, prints response and exits
- Aliases: `traecli`, `trae-agent`, `ta`

## OpenCode (`omo`)

```bash
# Launch via cmux integration (recommended)
cmux omo

# Launch in a specific pane
cmux send --surface <ref> 'cmux omo\n'
```

- `cmux omo` sets up a tmux shim so oh-my-openagent pane operations become native cmux splits
- Passes through all opencode arguments: `cmux omo --model claude-sonnet-4-6`

## General Patterns

Regardless of which agent CLI you use, the patterns are the same:

1. **Interactive mode first** — supports multi-turn conversation; agents can ask questions, recover from errors, and handle complexity
2. **Permission bypass is necessary** — autonomous worker agents need to skip permission prompts, otherwise they block. Only use in panes you created and control
3. **Non-interactive for simple tasks** — one-shot, independent, clearly-scoped tasks only
4. **Exchange long content via filesystem** — `cmux send` and `read-screen` are for short commands and status checks; long text and structured data go through the shared folder
