---
name: submit
description: Use when the user asks for a pull request (PR, pr, /pr) or wants one updated or ready to merge.
argument-hint: "PR number (optional)"
---

# Submit

Open or update a PR and get it ready without merging. A question about a PR is read-only; mentioning one isn’t permission to publish.

If building or verification remains, start with [implement](../implement/SKILL.md). Reuse an existing PR. For “submit all”, apply [the thread-wide scope](../implement/SKILL.md#thread-wide-scope).

## Describe the outcome

Follow the repository’s commit conventions and PR template. The template sets the format. Review your diff before opening, with the repository’s `review` skill if it has one.

Describe the current outcome, not the work log. Lead with who sees what change, using one concrete before-and-after example. Give the strongest evidence and say what remains uncertain. A short paragraph can cover a small change. For a large diff, link to the best place to start reviewing. When something changes, replace stale claims instead of appending history.

For visible UI changes, show screenshots before (on `main`) and after, or a short recording for a flow. Use only verified synthetic, public-safe local or dev state; otherwise give safe text evidence. Link only issues that are safe to share.

## Get it green

Work in rounds. Wait until the required checks and reviews have reported on the head commit, then fix everything in one push. Let CI notify you where the environment can. Otherwise check back once it should be done, not in a loop: the GitHub quota is shared.

- **Red check:** if your change caused it, reproduce it and fix the root cause. If not, rerun it once; hand off a second or unexplained failure.
- **Review comment:** check it against the code first, since reviewers can be wrong. Fix the class of bug, or disagree with evidence. Reply on every thread. If a reviewer wants to change the agreed outcome or take on new risk, explain the trade-off and recommend a course before you proceed.

## Done

Report one of two states:

- **Ready to land:** required checks pass on the head commit, every review thread is answered and nothing conflicts. If the user’s go or an owner’s standing rule covers the merge, continue with [land](../land/SKILL.md) unless they asked you to stop here.
- **Handed off:** a required check is still red or a conflict blocks. Never call this ready.
