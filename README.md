# Agent Skills

Framework-agnostic skills for AI coding agents. Works with Claude Code, Codex, Coco, OpenCode, and any agent that supports file-based skill discovery.

## Skills

| Skill | Purpose |
|---|---|
| [cmux](cmux/) | Multi-agent orchestration in cmux terminal |
| [lark-cli](lark-cli/) | Interact with Feishu/Lark via the official CLI |
| [user-proxy](user-proxy/) | Act as the user's proxy — align on goals, then drive tasks to completion |

## Setup

Clone this repo to a persistent location, then symlink it into your agent's skill discovery path.

```bash
git clone https://github.com/wangyuxinwhy/agent-skills.git ~/agents/skills
```

### Claude Code

```bash
ln -s ~/agents/skills ~/.claude/skills
```

### Codex

```bash
mkdir -p ~/.codex
ln -s ~/agents/skills ~/.codex/skills
```

### Coco / Trae

```bash
mkdir -p ~/.trae
ln -s ~/agents/skills ~/.trae/skills
```

### OpenCode

```bash
mkdir -p ~/.opencode
ln -s ~/agents/skills ~/.opencode/skills
```

### Project-level (any agent)

To make skills available only within a specific project:

```bash
cd your-project
ln -s ~/agents/skills .claude/skills    # Claude Code
ln -s ~/agents/skills .agents/skills    # Convention for other agents
```

> **Note:** Symlinks won't overwrite existing directories. If your agent already has a skills directory with its own skills, symlink individual skill folders instead:
>
> ```bash
> ln -s ~/agents/skills/cmux .claude/skills/cmux
> ln -s ~/agents/skills/lark-cli .claude/skills/lark-cli
> ln -s ~/agents/skills/user-proxy .claude/skills/user-proxy
> ```

## Skill Structure

Each skill follows the same pattern:

```
skill-name/
├── SKILL.md              # Core knowledge (loaded into context)
└── references/           # Detailed docs (loaded on demand)
    ├── topic-a.md
    └── topic-b.md
```

- `SKILL.md` is kept concise — only what the agent needs to know upfront
- `references/` contains detailed examples, gotchas, and workflows that the agent reads when it needs them
- This structure minimizes context window usage while keeping full information accessible

## Dependencies

- **cmux**: Requires [cmux](https://cmux.dev) terminal (macOS)
- **lark-cli**: Requires `npm install -g @larksuite/cli` and a Lark/Feishu app
- **user-proxy**: Requires cmux for multi-agent execution mode
