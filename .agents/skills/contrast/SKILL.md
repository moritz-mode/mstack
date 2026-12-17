---
name: contrast
description: Use when the user wants to compare the smallest complete solution with the most ambitious useful one.
---

# Contrast

**Intent.** Most proposals land in a muddy middle: bigger than the problem needs, smaller than the right answer. Contrast shows both ends. Give two independent subagents on the same model the same desired outcome and hard constraints at the same time. Both use [rethink](../rethink/SKILL.md) to start from scratch, each with one brief:

- **Min:** What is the smallest complete solution, not the smallest patch? Removing a step or building nothing may solve the problem. Say plainly what it leaves out.
- **Max:** What is the most ambitious useful solution if the existing design and migration cost don’t constrain you? Show what each extra capability buys for the same goal.

The same model answers both, so the difference between the answers comes from the brief and not from the model. If subagents are unavailable, develop both briefs separately and disclose that they were not independent.

**Done.** The user, or you, can choose between two concrete solutions, shown side by side the way the `show` skill shows things: the same view for both ends (a diff, a file tree, a component tree, a mockup, whichever fits the topic), so the eye compares shape with shape, and under it one short table with what each changes, what each costs, and what each leaves open. Little prose around it. Then your own call: min, max, or min now with the named step towards max, and why. Often the best answer is the part of max that fits into min; say so when you see it. A good round also says when both ends are the same solution, because then the question is settled.

Each side gets the facts and files it needs, and nothing about your own preference or the other side’s answer. Each sketches its solution first, then checks what matters in the code or data. Once both proposals are in, compare them against real dependencies, user habits, effort and migration costs.

**Limits.**

- Both sides advise; you decide and stay responsible. Neither edits, commits, sends, or changes anything.
- Keep each side as small as a `consult` question: a bounded problem, a few reads, a short answer. Max describes the best solution, it does not build it.
- One round. Do not ask again until an answer agrees with you.
- A question about what the user wants goes to the user, not into a round.

**Model selection**

- Use the model the user names; otherwise use [pick](../pick/SKILL.md). Keep both briefs on the same model. Multiple named models mean one pair per named model.
- Subagents that only read can, if authorized, share your machine and see your working tree as it stands.
