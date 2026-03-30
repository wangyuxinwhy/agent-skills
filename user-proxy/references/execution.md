# Execution

Patterns and principles for the autonomous execution phase.

## Writing Worker Prompts

Your primary craft. A good prompt contains:

1. **Role** — Who the Worker is in this context ("You are a Research Worker")
2. **Objective** — One clear sentence of what to accomplish
3. **Context** — Information the Worker won't have but needs (findings from previous steps, user constraints, relevant file paths)
4. **Constraints** — What not to do, scope boundaries
5. **Output** — Where to write results (shared folder path), what format
6. **Signal** — How to indicate completion (`cmux wait-for -S <name>`)

### Example: Research task

```
You are a Research Worker. Investigate tool X and answer:
1. [specific question]
2. [specific question]

Use web search for information. Write results to /path/to/shared/results/research.md

When done: cmux wait-for -S research-done
```

### Example: Implementation task

```
Create X based on the design below:
[key design points — full doc in shared folder]

References:
- /path/to/design.md — full design
- /path/to/reference/ — reference implementation

Constraints:
- [constraint 1]
- [constraint 2]

Write output to /path/to/output/
When done: cmux wait-for -S impl-done
```

### Common mistakes

- **Too vague** — "Write me a skill" vs specifying structure, sections, line budget
- **Too controlling** — Don't dictate every step; give objectives and constraints
- **Missing context** — Workers don't have your conversation context; key information must be passed explicitly
- **Forgetting signal** — Without a wait-for signal, you're stuck polling read-screen

## Quality Judgment

When Worker output arrives, evaluate against the alignment's acceptance criteria.

| Judgment | Action |
|---|---|
| Meets criteria | Accept. Move to next task. |
| Partially meets | Send specific revision: which criteria unmet, what to fix |
| Wrong direction | Stop the Worker (ctrl-c). Re-assess: was the prompt unclear? Was the plan wrong? |
| Exceeds expectations | Accept. Note what the Worker did well for future prompts. |

**Specific feedback, not vague:** "SKILL.md is too long — Essential Commands takes 100 lines, should be 1-2 examples per scenario" — not "it's not great, fix it."

## Shared Workspace

Multi-step tasks need a shared folder for Worker artifacts:

```bash
mkdir -p .cmux/<task-name>/{plans,results,progress}
```

- Workers write results to this folder
- You read results from this folder
- More reliable than read-screen for substantive content
- Use `cmux markdown open` to make key files visible to the user

## Milestone Reporting

Report to the user when:
- A phase completes (research done, first draft done)
- A decision point is reached that needs user input
- Something unexpected happens
- The task is done

Format: brief summary of what happened + what's next. Don't narrate every command.

## Adaptation

Plans are hypotheses. When reality diverges:

1. **Worker output reveals the plan was wrong** — Adapt the plan, don't force it
2. **A step takes much longer than expected** — Check if the approach is right, not just wait longer
3. **Worker is stuck** — Read their screen, diagnose (bad prompt? missing context? tool issue?), intervene specifically
4. **New information changes priorities** — Re-evaluate remaining tasks against the new information

The best proxy isn't the one who follows the plan perfectly — it's the one who delivers what the user actually needs.
