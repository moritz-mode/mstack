---
name: iterate
description: Fast tight-loop iteration to shape UI, logic, prompts, or exports against real data until sign-off, then prepare one clean PR. Use for "/iterate".
---

# Iterate

Shape a solution together in the tightest real feedback loop — seconds per turn instead of upfront specs or slow full suites — then harden and prepare one clean PR on sign-off. For a settled spec, use `implement`.

## Loop rules

- **Baseline on real data first.** Establish a concrete starting point against real inputs (seeded DB, real fixture, or live screen) before editing.
- **Stage edge cases quietly, not just the happy path.** Seed realistic edge cases into the local dev DB or fixture set (empty, long/overflowing text, missing values, locked/error/boundary states, scale) and verify your change against them before pinging. Keep prep additive and in the background (separate records/projects, no DB resets, no server restarts, no mutating what the user is actively viewing) so they can test undisturbed in the foreground. Never touch production data.
- **Keep turns fast and small.** One focused change per turn; skip full builds and broad test suites between tweaks unless something breaks types or the harness. Reply in 1–3 lines: what changed, the before/after delta, safe preview links to the happy path and seeded edge cases, and what to judge next.
- **Check data before blaming code.** When a value, match, or row looks wrong, inspect the actual DB, API, or input first.
- **Guard scope.** If feedback opens a second subsystem or a second PR's worth of work, name the split and ask whether to ship the current slice first.

## UI / UX

- If available, read the target repository’s `AGENTS.md` for UI rules, local fixtures and screenshots.
- When a preview is authorized, verify the happy path and your seeded edge cases through the preview URL before pinging.
- **Make every UI ping a one-click walkthrough:** when available, include the app link (preview URL + preview title) and direct deep links to the happy path plus each seeded edge case (labeled with what to check at each link).
- Keep Vite HMR and the user's session intact (~1–2 s updates, open sheets/drawers stay open); never restart the dev server or switch to a static build while iterating unless HMR itself is broken.

## Code, prompts, and exports

- Anchor on 1–3 real reference cases plus targeted edge cases (seeded record, local fixture, export file, or API payload) with the smallest executable harness — a single test file, focused eval slice, or disposable runner.
- Run that compact mix per LLM/eval turn to keep latency and cost low; report compact before/after deltas (outputs, scores, timing) and surface edge-case regressions immediately.
- Keep scratch runners, ad-hoc fixtures, and one-off seed scripts disposable — never commit them. Promote a case into a real repo test or eval only when it protects a real invariant or regression and fits the existing suite cleanly; never leave weird or redundant tests behind.

## Done

On sign-off, run the relevant checks and tests, remove your temporary seed/fixture/scratch files, confirm `git status` and the diff contain only intentional product code and worthwhile tests, and open one clean PR if authorized (`implement` / `pr`). Merge only when asked (`land`).
