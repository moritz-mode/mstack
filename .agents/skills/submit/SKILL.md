---
name: submit
description: Use when the user asks for a pull request (PR, pr, /pr) or wants one updated or ready to merge.
argument-hint: "PR number (optional)"
---

# Submit

Answer questions read-only. Mentioning a PR is not permission to publish. When authorized, open or update a PR and get it ready without merging.

Check existing work first. If building or verification remains, start with [implement](../implement/SKILL.md). Reuse the existing PR and skip completed steps. For “submit all”, apply [the thread-wide scope](../implement/SKILL.md#thread-wide-scope) and stop at readiness for each PR.

## Opening & body

- Follow the target repository's PR template and commit conventions (`.github/PULL_REQUEST_TEMPLATE.md` and `AGENTS.md` when present). The template sets section names, order and any ratings.
- Review your own diff before opening. Use the target repository's `review` skill if it has one.
- First explain in plain English what fails or is missing, who it affects and what changes for them. For internal work, say what the reader can now see or do.
- Follow with evidence: implementation details and the exact test or command that failed before and passes now. Add a diagram or diff only if it helps. One paragraph is enough for a small fix; delete unused template sections.
- **Media in Artifacts:** Visible UI changes require before/after screenshots (shoot before on `main`) plus a <30s recording when screenshots cannot show a multi-step flow. Use only verified synthetic, public-safe local/dev state; otherwise give safe text evidence instead. Docs-, skill-, or tooling-only PRs need no media.
- **Links:** List related issues that are safe to share and distinguish closing work from partial work.

## Keeping it green (babysit rounds)

Work in rounds once the required checks and reviews report on the head commit — never push mid-round and pay for CI twice.

1. **Inspect:** Check failing checks (`gh pr checks`), unanswered review threads, and conflicts (report them).
2. **Triage red checks:** If the failure is unrelated, rerun once only if authorized; a second failure or unexplained red check is **handed off**, never called green. For failures caused by the change, read failing logs, reproduce locally, and fix the root cause.
3. **Answer reviews:** Verify every comment against code first (bots can be wrong). Fix the class of bug, reply with evidence if disagreeing, or link a follow-up. Resolve implementation feedback yourself. If a reviewer proposes changing the agreed outcome or taking on new risk, explain the trade-off and recommend a course of action before proceeding.
4. **Bundle & wait:** If fixes are needed, push one conventional commit per round, reply `Fixed in <sha>: <how>` on each addressed thread, refresh the PR body, and wait. On GitHub, use `gh pr checks <number> --watch` where appropriate.

**GitHub quota is shared:** before looping over runs or PRs state the call budget and fetch jobs once per run.

## Done

Report with a concise `show` summary in one of two states:
- **Ready to land:** Required checks pass on the head SHA, every review thread has a reply after its last comment, and only user approval or human reviewers remain.
- **Handed off:** A required check remains red (rerun failed/pending or unexplained) or a conflict blocks. Never call this ready.
