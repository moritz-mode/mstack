---
name: implement
description: Use when the user wants an agreed feature, fix, test, eval or background job built and verified.
---

# Implement

Implement the spec, Linear issue, or fix following the repo's conventions and flow (`AGENTS.md` in the target repository, if present). Keep each rule in one place in production code. Make mistakes impossible by design where you can. Show screenshots on UI slices.

## Thread-wide scope

“Implement all”, “submit all” and “land all” (including “all changes”) cover all actionable work discussed in this thread up to that message, across PRs and repositories. Respect holds and later corrections. Leave out rejected or parked alternatives and unrelated work.

“All” changes the scope, not where to stop: implement after verification, submit at PR readiness, land after the verified merge.

## Build

- **Intended behavior first.** Before calling something a bug or changing what customers receive (prices, totals, exports, documents) or the goldens that pin it, check the accepted decisions, docs and standards. Such a change needs a cited source or the user's OK.
- For a reported bug, use the target repository’s `TRIAGE.md` if it has one. Don’t guess the environment.
- **Remove the class, not the case.** Fix the structural cause (delete the dead path, give state one owner, narrow the type) instead of patching symptoms with special cases, flags, timers, or fallbacks. Verify the outcome. Keep a test only if it catches a consequential mistake the design still allows. Test what the caller observes, not how the code works.
- **General case.** Never overfit a schema, prompt, skill or test to one project or demo. Work sized by user input must always complete, never be capped.
- **Prefactor & delete as you go.** Clean up the surrounding path and remove superseded code, comments, and docs in the same PR — leave no shims or extended workarounds. Upgrade runtimes/deps when it improves the codebase cleanly without breaking things.

Where the project has no convention of its own: keep business rules pure and I/O at the edges, keep single-use code next to its caller, parse once at the boundary, throw typed errors and use domain names instead of explanatory comments.

## Done

- Run focused checks first. While they run, continue independent work without changing what’s under test. If a run fails or stalls, isolate the cause before repeating it. All required checks pass on the final changes.
- Every behavior in the spec holds end to end, including loading, empty, error and permission states in a UI and every reader of changed data.
- You reviewed your own diff, with the target repository's `review` skill if it has one.

Stop here. Implementation alone doesn’t authorize publishing or merging.
