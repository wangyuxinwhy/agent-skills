# Not in cmux?

If the `CMUX_WORKSPACE_ID` environment variable is empty, you are not running inside a cmux terminal. Here are your options:

## Install cmux

Download and install cmux from [cmux.dev](https://cmux.dev), then re-run the current task inside a cmux terminal.

cmux provides:
- Visual split layouts that make multi-agent collaboration visible at a glance
- Sidebar status tracking (progress bars, status pills, log entries)
- Native CLI orchestration (`cmux send`, `cmux read-screen`, `cmux wait-for`)
- macOS desktop notifications

## Multi-agent collaboration without cmux

cmux makes orchestration more intuitive, but it's not required. Alternatives:

- **Subprocesses / subagents** — Most agent frameworks support launching child agents in the background (e.g., Claude Code's Agent tool, Codex subprocesses). No visual split panes, but functionally equivalent.
- **Filesystem coordination** — Create a shared folder where agents exchange intermediate results and status via files. This is the most universal coordination method, independent of any terminal.
- **Framework built-in capabilities** — Some agent frameworks already have built-in multi-agent orchestration. Check your agent CLI's documentation.

The core collaboration methodology (identify topology, set up a coordinator, create a shared workspace, let agents stay flexible) applies with or without cmux. The advantage of cmux is making the collaboration **visible**.
