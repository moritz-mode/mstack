---
name: tune
description: Improve an agent's instructions, skills or tools when it keeps missing context, making the same mistake or asking avoidable questions.
---

# Tune

Take a run that went sideways. At the first bad choice, what could the agent see? Fix the environment at that point.

If a rule is buried, move it beside the code that applies it. If a command fails silently, make the failure useful. If a dangerous action must never happen, enforce the boundary in the tool. A longer warning still leaves the action possible.

Keep shared instructions short enough to justify reading on unrelated tasks. Give a specialized skill a clear trigger, the outcome to aim for and a way to tell if it worked. Cut advice a better agent would have to ignore.

Try the original task with fresh context, then a neighboring task that shouldn't trigger the guidance. Without a fresh run, walk through both and call the result a prediction. Show what became easier and what text or tooling can now go away.

Choose the reference that fits the failure:

- Missed or conflicting rules: [instructions](references/instructions.md).
- Lost facts or repeated searches: [context](references/context.md).
- Wrong calls or uncertain results: [tools](references/tools.md).
- Different models or settings to compare: [model choice](references/models.md).
