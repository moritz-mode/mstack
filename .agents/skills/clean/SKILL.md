---
name: clean
description: Use when existing code, interfaces or text should be easier to understand, use or change without rethinking the approach.
---

# Clean

Keep the goal and approach. Find the cleanest coherent solution for the next person who has to understand, use or change it. What will the reader, user or caller no longer have to figure out or keep in sync?

Sometimes that means cutting a step. Sometimes it means giving a concept a name, adding a clarifying sentence or putting related code together. If the approach itself is the problem, use [rethink](../rethink/SKILL.md).

**Start read-only.** Try the actual task. Open only the guides that fit. Combine them when the task crosses boundaries, such as a PDF that needs both layout and wording changes.

- [Code](references/code.md): follow the behavior through its callers.
- [Interfaces and rendered documents](references/visuals.md): follow the task across screens or pages.
- [Text](references/text.md): make the point easier to grasp and act on.

**Show before editing.** Use [show](../show/SKILL.md) to compare the current state with clearly labeled proposals, using a focused diff, an annotated view or another fitting visual. Rank meaningful changes by impact. Say briefly what each would improve, flag material trade-offs and recommend where to start.
For `clean cutover`, show both [migration and removal](references/code.md#cutover).

Let the user choose or confirm the scope before editing. If they already authorized an exact change, show it first and make only that change.

Repeat the actual task after the edit. Say what got easier and what stayed intact. If you couldn't verify either version in use, name the gap.
