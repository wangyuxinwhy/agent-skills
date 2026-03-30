---
name: cmux
description: "Multi-agent orchestration in cmux — the native macOS terminal built for AI agents. Use this skill whenever you need to: coordinate multiple agents in split panes, set up a Manager/Worker topology, run parallel tasks with visual tracking, orchestrate structured collaboration (debates, reviews, research, pair programming), or manage agent lifecycles in cmux. Also triggers when the user mentions cmux, split panes for agents, multi-agent layout, terminal multiplexer for agents, multiple agent instances, parallel sessions, fan-out tasks, agent pipeline, or wants agents to work side-by-side or collaborate. If CMUX_WORKSPACE_ID is set in the environment, this skill applies to any multi-agent or pane-management request."
---

# cmux Multi-Agent Orchestration

Orchestrate multiple AI agents in cmux with spatial layouts, flexible coordination, and visual progress tracking.

## Layer 1: cmux Fundamentals

### Prerequisite

```bash
echo $CMUX_WORKSPACE_ID
```

If empty, you are **not running inside cmux** — capabilities below are unavailable. See [references/setup.md](references/setup.md) for install instructions or alternative approaches.

### What cmux Is
 
cmux is a native macOS terminal designed for AI agent workflows, exposing its entire UI as a scriptable CLI. It is **agent-framework-agnostic** — any agent CLI that runs in a terminal can be orchestrated through cmux. See [references/agent-launchers.md](references/agent-launchers.md) for specific agent launch details.

### Hierarchy

```
Window → Workspace (sidebar tab) → Pane (split region) → Surface (tab within pane)
```

Short refs: `workspace:1`, `pane:1`, `surface:2`.

- `cmux identify --json` — discover your current context
- `cmux --json new-split ...` — create a pane and get the new surface ref (parse `surface_ref` from JSON output)
- `cmux --help` and `cmux <command> --help` — look up any command's full usage

### Essential Commands

The most frequently used commands for orchestration. For full reference, run `cmux --help`. For common pitfalls, see [references/gotchas.md](references/gotchas.md).

```bash
# Orientation — always do this first
cmux identify --json
cmux tree --all

# Layout
cmux new-split right          # side-by-side (comparative tasks)
cmux new-split down           # stacked (hierarchical tasks)
cmux new-workspace --cwd ~/project   # new workspace for complex tasks

# Communication — the core of agent orchestration
cmux send --surface <ref> "command\n"
cmux send-key --surface <ref> ctrl-c
cmux read-screen --surface <ref> --lines 50

# Synchronization — coordination primitive between agents
cmux wait-for <name> --timeout 60    # block until signaled
cmux wait-for -S <name>              # send the signal, unblock waiters

# Progress — keep the user informed via sidebar
cmux set-status role "Manager" --icon person.fill --color "#4A90D9"
cmux set-progress 0.5 --label "Working..."
cmux log --level info --source "manager" -- "Status update"
cmux notify --title "Done" --body "Task complete"

# Visibility — make agent work visible to the user
cmux markdown open <file.md>          # live-updating formatted markdown viewer

# Cleanup
cmux close-surface --surface <ref>
cmux close-workspace --workspace <ref>
```

### Layout Strategy: Thinking in Space

Layout encodes the **structure of collaboration**. Choose splits based on the relationship between agents:

| Relationship | Layout | Why |
|---|---|---|
| Adversarial / comparative (debate, A/B test) | Vertical split (`new-split right`) | Side-by-side invites comparison |
| Hierarchical (manager + workers) | Manager on top, workers below (`new-split down`) | Top = oversight, bottom = execution |
| Manager + two adversarial workers | Top-bottom first, then left-right in bottom | Manager sees both; workers side-by-side for comparison |
| Sequential pipeline (A → B → C) | Left-to-right splits | Mirrors data flow direction |
| Independent parallel tasks | Grid (split right, then each side split down) | Equal visual weight |

**Principle:** The spatial arrangement should make the task's logical structure visible at a glance. If someone walks up to the screen, the layout alone should hint at what's happening.

### Launching Agents in a Pane

Launch any agent CLI in a surface via `cmux send`. **Prefer interactive mode** — it supports multi-turn conversation, so agents can recover from errors and handle complexity. Only use non-interactive mode for simple one-shot tasks.

See [references/agent-launchers.md](references/agent-launchers.md) for each agent CLI's launch commands and parameters.

### Safety Rules

- **Only operate on surfaces you created** — the user may be typing elsewhere. Always target by the ref returned at creation time.
- **Identify before acting** — `cmux identify --json` before topology changes; `cmux tree --all` before adding panes. Create a new workspace if the current one is already crowded.
- **Don't steal focus** — avoid `select-workspace` or `focus-pane` unless asked.
- **Clean up** — close surfaces and workspaces you created when done.

For permission-bypass flags, error recovery, and more pitfalls, see [references/gotchas.md](references/gotchas.md).

## Layer 2: Multi-Agent Collaboration

Layer 1 gives you primitives. Layer 2 teaches you how to **think about** multi-agent collaboration — not fixed recipes, but a methodology for designing effective agent interactions.

### Designing Collaboration: A Methodology

When a user wants multiple agents to work together, follow this thinking process:

**1. What is the collaboration topology?**

Identify the relationship between agents. Adversarial (debate), parallel (research), sequential (pipeline), or supervisory (review)? This determines everything else.

**2. Does it need a coordinator?**

Almost always yes. A Manager (or referee, or chairperson) who coordinates the interaction produces far better results than agents communicating directly. The Manager can reframe, summarize, challenge, and steer — it adds intelligence to the orchestration, not just plumbing.

For example, in a debate: don't just pass Agent A's raw argument to Agent B. Have the Manager digest it, extract the key claims, and present them to Agent B with context. This produces sharper rebuttals than raw passthrough.

**3. Choose the spatial layout.**

Use the Layout Strategy table above. The layout should make the collaboration structure visible at a glance.

**4. Set up a shared workspace.**

Multi-agent collaboration needs a dedicated folder for intermediate artifacts. Create it in the project directory so results are associated with the project and survive the session:

```bash
mkdir -p .cmux/<task-name>/{plans,results,progress}
```

Purpose:
- `plans/` — collaboration plan, role assignments, task breakdown
- `results/` — each agent's outputs and intermediate results
- `progress/` — task progress records, round status

Both Manager and Workers exchange information through this folder. This is more reliable than passing everything through `read-screen`, especially for longer content. Use `read-screen` for quick status checks; use the filesystem for substantive content.

**Make the collaboration visible.** Use `cmux markdown open` to display key files in a live-updating viewer panel alongside the agent panes. The viewer re-renders automatically when the file changes on disk, so as agents write plans, progress updates, or results to the shared folder, the user sees formatted output in real time — without switching panes.

```bash
cmux markdown open .cmux/<task-name>/plans/plan.md          # show the collaboration plan
cmux markdown open .cmux/<task-name>/results/summary.md     # show live synthesis
```

This bridges the shared folder and visual feedback: agents write to files, the user sees formatted results.

**5. Choose communication and synchronization.**

- **Interactive agents** (recommended): Launch an agent in each pane. The Manager sends tasks via `cmux send`, checks status via `cmux read-screen`, and exchanges substantive content through the shared folder.
- **One-shot agents**: Only for simple, well-defined tasks where each agent works independently.
- **`wait-for` signal synchronization**: Workers send `cmux wait-for -S <signal-name>` when done; Manager waits with `cmux wait-for <signal-name> --timeout 300`. More reliable than polling `read-screen` for sentinel strings.

**6. Let agents be flexible.**

Don't script every interaction. Give agents clear roles and goals, then let them work. The Manager observes, intervenes when needed, and synthesizes results — but doesn't micromanage every turn. The best multi-agent outcomes emerge from intelligent agents with clear mandates, not from rigid choreography.

### Collaboration Patterns

These are starting points, not rigid templates. Adapt them to your specific task.

#### Structured Debate

Two or more agents argue different positions, coordinated by a Manager who acts as chairperson.

**Core philosophy:** Good debate needs a neutral moderator who doesn't just relay arguments but actively structures the discourse — extracting key claims, identifying where arguments actually conflict vs. talk past each other, and pushing each side to address the strongest version of the opposing argument.

**Key design choices:**
- The Manager reads each side's output, distills the core arguments, and presents them to the other side with framing that encourages direct engagement
- The Manager decides when a round is complete and what the next round should focus on (not predetermined)
- The Manager synthesizes a final analysis that identifies the strongest arguments from each side

#### Parallel Research

Fan out a question to multiple agents, each investigating a different angle. The Manager defines the angles, monitors progress, and synthesizes findings.

**Key design choices:**
- Give each researcher a distinct angle or constraint — overlapping scope wastes effort
- The Manager monitors progress via `read-screen` and can redirect a researcher going down an unproductive path
- Synthesis is the hardest part: the Manager must reconcile conflicting findings, not just concatenate results

#### Code Review / Pair Programming

One agent writes, another reviews. The Manager (or the reviewer itself) acts as the coordination layer.

**Key design choices:**
- The reviewer should see the writer's work at meaningful checkpoints, not character-by-character
- Feedback flows through the Manager, who can prioritize which review comments are most important
- The writer should have the autonomy to push back on review comments — this is a dialogue, not a one-way gate
