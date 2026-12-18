---
name: submit
description: Use when the user asks for a pull request (PR, pr, /pr) or wants one updated or ready to merge.
argument-hint: "PR number (optional)"
---

# Submit

Answer questions read-only. Mentioning a PR is not permission to publish. When authorized, open or update a PR and get it ready without merging.

Check existing work first. If building or verification remains, start with [implement](../implement/SKILL.md). Reuse the existing PR and skip completed steps. For “submit all”, apply [the thread-wide scope](../implement/SKILL.md#thread-wide-scope) and stop at readiness for each PR.

## Opening & body

Follow the repository’s commit conventions and PR template (`AGENTS.md` and `.github/PULL_REQUEST_TEMPLATE.md` when present). The template sets the format, section order and ratings. Review your diff before opening, using the repository’s `review` skill if available.

Describe the current outcome, not the work log. Lead with who sees what change using one concrete before-and-after example. Give the strongest evidence and say what remains uncertain. For a regression, show the same case failing before and passing now.

A short paragraph can cover a small change. For a large diff, link to the best place to start reviewing rather than listing files. Link only safe-to-share issues and distinguish what this PR closes from partial progress.

For visible UI changes, capture screenshots before (on `main`) and after. Add a recording under 30 seconds if screenshots miss a multi-step flow. Use only verified synthetic, public-safe local or dev state; otherwise give safe text evidence instead.

## Keeping it green (babysit rounds)

Work in rounds once the required checks and reviews report on the head commit — never push mid-round and pay for CI twice.

1. **Inspect:** Check failing checks (`gh pr checks`), unanswered review threads, and conflicts (report them).
2. **Triage red checks:** If the failure is unrelated, rerun once only if authorized; a second failure or unexplained red check is **handed off**, never called green. For failures caused by the change, read failing logs, reproduce locally, and fix the root cause.
3. **Answer reviews:** Verify every comment against code first (bots can be wrong). Fix the class of bug, reply with evidence if disagreeing, or link a follow-up. Resolve implementation feedback yourself. If a reviewer proposes changing the agreed outcome or taking on new risk, explain the trade-off and recommend a course of action before proceeding.
4. **Bundle & wait:** If fixes are needed, push one conventional commit per round and reply `Fixed in <sha>: <how>` on each addressed thread. Replace stale claims and evidence in the PR body instead of appending commit, rebase or test histories. Checks live in CI, fixes in review replies. Wait for the round to settle. On GitHub, use `gh pr checks <number> --watch` where appropriate.

**GitHub quota is shared:** before looping over runs or PRs state the call budget and fetch jobs once per run.

## Done

Report with a concise `show` summary in one of two states:
- **Ready to land:** Required checks pass on the head SHA, every review thread has a reply after its last comment, and only user approval or human reviewers remain.
- **Handed off:** A required check remains red (rerun failed/pending or unexplained) or a conflict blocks. Never call this ready.
