---
name: contrast
description: Compare the smallest elegant fix (Min) against the ideal unbounded design (Max) using two parallel subagents on the same model. Use for "/contrast".
---

# Contrast

**Intent.** Most proposals land in a muddy middle: bigger than the problem needs, smaller than the right answer. Whoever decides then cannot see what the cheap fix gives up or what the full solution buys. Contrast shows both ends. Two subagents on the same model get the same problem at the same time, as in `consult`, but each with one brief:

- **Min:** the smallest, most elegant solution. The least change that really solves the problem; a deleted line beats an added one. It says plainly what it leaves unsolved.
- **Max:** the best possible solution, as if work, refactor size, and migration cost did not exist. What the problem deserves when done right, and what else that would fix on the way.

The same model answers both, so the difference between the answers comes from the brief and not from the model. If subagents are unavailable, develop both briefs separately and disclose that they were not independent.

**Done.** The user, or you, can choose between two concrete solutions, shown side by side the way the `show` skill shows things: the same view for both ends (a diff, a file tree, a component tree, a mockup, whichever fits the topic), so the eye compares shape with shape, and under it one short table with what each changes, what each costs, and what each leaves open. Little prose around it. Then your own call: min, max, or min now with the named step towards max, and why. Often the best answer is the part of max that fits into min; say so when you see it. A good round also says when both ends are the same solution, because then the question is settled.

Each side gets the problem, the goal, the constraints, and the facts and files it needs, and nothing about your own preference or about the other side's answer. Each takes its brief seriously: min does not grow to be safe, max does not shrink to be realistic. Both check what matters in the code or data themselves and stay short.

**Limits.**

- Both sides advise; you decide and stay responsible. Neither edits, commits, sends, or changes anything.
- Keep each side as small as a `consult` question: a bounded problem, a few reads, a short answer. Max describes the best solution, it does not build it.
- One round. Do not ask again until an answer agrees with you.
- A question about what the user wants goes to the user, not into a round.

**Facts** — see `consult` and `tune` ([models.md](../tune/references/models.md)) as newer models ship.

- Model: the one the user names; otherwise pick a strong available model. Multiple named models mean one pair per named model.
- Subagents that only read can, if authorized, share your machine and see your working tree as it stands.
