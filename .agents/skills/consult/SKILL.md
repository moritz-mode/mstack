---
name: consult
description: Get an independent, unbiased second opinion from another strong model family when stuck, facing hard trade-offs, or before big/irreversible decisions. Use for "/consult".
---

# Consult

**Intent.** After working on a problem, a model defends its first framing and stops seeing it fresh. An independent second opinion from a strong model in a **different model family** breaks tunnel vision early enough to change course—use it proactively on hard tasks, loops, or undefined decisions without waiting to be asked.

## Done

You hold an independent opinion and have acted on it: your answer or plan states what the reviewer saw differently and what you adopted or rejected and why. A good second opinion is short, takes a clear position, names what would change its mind, and cites evidence it verified itself.

## How to ask

- **Keep the prompt unbiased.** Pass the problem, goal, constraints, and the exact authorized facts/files to inspect—never your conclusion, preferred option, or history. Describing options is fine; ranking them is not. If reviewing a plan, frame it as "a plan under review", not yours.
- **Ask for fresh framing and taste.** Ask the reviewer to question assumptions, reason from established practice, judge simplicity/craft as well as correctness, and say plainly if the current direction is already sound.
- **One reviewer for most calls; two on different families (blind to each other) for large or expensive-to-reverse decisions.** When they disagree, resolve on evidence or surface the trade-off to the user.

## Limits

- **Strictly read-only.** The reviewer advises; you decide and stay responsible. It never edits, commits, sends, or mutates anything.
- **Keep it bounded.** A focused question, a few reads/checks, a short answer. Ask the user before spending heavily relative to the task.
- **Do not repeat a round merely to seek agreement.** Do not ask a reviewer what a direct read, test, or the user can answer.

## Facts

See `tune` ([models.md](../tune/references/models.md)) as newer generations ship.

- **Different-family rule:** Pick a strong model from a *different* lab than your own thread. If no authorized independent reviewer is available, say so rather than claiming a second opinion.
- **Machine:** Read-only reviewers can share your working tree when authorized.
