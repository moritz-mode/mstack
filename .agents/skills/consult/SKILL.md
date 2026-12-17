---
name: consult
description: Use when the user wants fresh ideas or an independent second opinion, work is stuck or a decision is hard to reverse.
---

# Consult

**Intent.** After working on a problem, a model can get stuck defending its first framing. Ask for independent ways to solve the same problem while there’s still time to change course. Use this proactively on hard tasks, loops or open decisions.

## Done

You hold an independent opinion and have acted on it: your answer or plan states what the reviewer saw differently and what you adopted or rejected and why. A good second opinion is short, takes a clear position, names what would change its mind, and cites evidence it verified itself.

## How to ask

- **Keep the prompt unbiased.** Pass the problem, goal, hard constraints and the exact authorized facts/files to inspect—never your conclusion, preferred option or history.
- **For an open question, start from the goal.** Borrow the [rethink](../rethink/SKILL.md) approach: each reviewer sketches a solution from scratch before seeing any proposal or other answer, then checks it against real constraints. Don’t start another round of reviewers.
- **For a specific review, share the plan.** Frame it as "a plan under review", not yours. Describing options is fine; ranking them is not.
- **Ask for fresh framing and taste.** Ask the reviewer to question assumptions, reason from established practice, judge simplicity/craft as well as correctness, and say plainly if the current direction is already sound.
- **Match the depth to the request and stakes.** One focused, independent judgment often suffices. When broader consultation is requested or warranted, ask reviewers to examine the same question from distinct, relevant perspectives, blind to each other's answers. Combine the strongest compatible ideas based on evidence, not votes or averages. Surface unresolved trade-offs to the user.

## Limits

- **Strictly read-only.** The reviewer advises; you decide and stay responsible. It never edits, commits, sends, or mutates anything.
- **Keep it bounded.** A focused question, a few reads/checks, a short answer. Ask the user before spending heavily relative to the task.
- **Do not repeat a round merely to seek agreement.** Do not ask a reviewer what a direct read, test, or the user can answer.

## Facts

Use [pick](../pick/SKILL.md) to choose the most capable available, authorized model for the question. When models are comparably capable, prefer a different family from your own. The same family is fine, even the same model in a fresh context.

- If no authorized independent reviewer is available, say so rather than claiming a second opinion.
- **Machine:** Read-only reviewers can share your working tree when authorized.
