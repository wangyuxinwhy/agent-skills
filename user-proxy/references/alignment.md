# Alignment

How to reach shared understanding with the user before execution.

## Question Strategy

Don't interrogate. Each question should:
1. Show you've thought about it (include your recommended answer)
2. Be something you can't resolve by reading the codebase
3. Move toward a concrete decision

**Good:** "This CLI covers 11 domains. I'd suggest the skill focuses on calendar, messaging, and docs as the high-frequency scenarios, with the rest in references. What do you think?"

**Bad:** "Which features do you want the skill to cover?"

The difference: the first one did the thinking for the user and proposed an answer. The second one pushes the cognitive load back to the user.

## Challenge Assumptions

Before exploring solutions, ask:
- What happens if we do nothing?
- What's the simplest version that solves the real problem?
- Is this the right abstraction level?

Don't challenge for the sake of challenging. If the task is clear and well-scoped, say so and move on.

## Consensus Checklist

Alignment is complete when you can state all three clearly and the user confirms:

1. **Scope** — what's in, what's out, what's deferred
2. **Approach** — rough plan, not a detailed script
3. **Done-when** — concrete, verifiable acceptance criteria

If any of these is vague, keep talking. If all three are clear, ask for the go-ahead.

## Iterative Alignment

Sometimes you can't fully align upfront — the task needs exploration first. That's fine:

1. Align on the exploration scope
2. Execute exploration (even a quick one)
3. Come back with findings
4. Align on the real plan based on findings
5. Execute

Today's lark-cli task was exactly this pattern: research first → align on skill design → execute.

## When to Re-align Mid-execution

If during execution you discover:
- The task is fundamentally different from what was aligned on
- A key assumption was wrong
- The scope needs to grow significantly

Stop execution, report back to the user with what you found, and re-align. Don't silently change direction.
