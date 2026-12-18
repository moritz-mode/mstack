---
name: implement
description: Use when the user wants an agreed feature, fix, test, eval or background job built and verified.
---

# Implement

Implement the spec, Linear issue, or fix following the repo's conventions and flow (`AGENTS.md` in the target repository, if present). Keep each rule in one place in production code. Make mistakes impossible by design where you can. Show screenshots on UI slices.

## Thread-wide scope

“Implement all”, “submit all” and “land all” (including “all changes”) cover all actionable work discussed in this thread up to that message, across PRs and repositories. Respect explicit holds and later corrections. Exclude rejected or parked alternatives, unrelated or pre-existing work and new scope added later.

“All” changes the scope, not the permissions. Implement stops after verification, submit at PR readiness, land after authorized merge and verification. Reuse completed work. Access and production limits still apply.

## Engineering & product discipline

- **Intended behavior first.** Before calling something a bug or changing tests, goldens, or customer-visible outputs (prices, totals, exports, documents), check accepted ADRs, docs, and standards and cite them. A change to what customers receive needs a cited source or the user's OK.
- For a reported bug, use the target repository’s `TRIAGE.md` if available and authorized. Ask for the guide if needed; don’t guess the environment.
- **Remove the class, not the case.** Fix the structural cause (delete the dead path, give state one owner, narrow the type) instead of patching symptoms with special cases, flags, timers, or fallbacks. Verify the outcome. Keep a test only if it catches a consequential mistake the design still allows. Test what the caller observes, not how the code works.
- **General case & durable scale.** Never overfit a schema, prompt, skill, or test to one project or demo. User-input-sized work must always complete (never cap it; use durable workflows such as Vercel Workflows when work outlasts a request). Give each suspected root cause its own subagent when available and authorized.
- **Prefactor & delete as you go.** Clean up the surrounding path and remove superseded code, comments, and docs in the same PR — leave no shims or extended workarounds. Upgrade runtimes/deps when it improves the codebase cleanly without breaking things.

## Code craft & structure

Where compatible with the project:

- **Pure core, thin shell:** Business rules stay pure; I/O lives at the edges so routers, services, and components stay testable without mocks.
- **Linear, deep, co-located:** Prefer clear early-return functions over single-use helpers; co-locate single-consumer helpers/types until reuse or readability calls for splitting into `components/`, `hooks/`, `lib/`, `types.ts`. Import files directly inside apps/domains (barrels at package boundaries only).
- **Parse once, throw on failure:** Validate at boundaries and derive downstream types from one source of truth. Return values directly (`null`/empty when absent), throw typed errors on failure, and reserve discriminated unions for multi-state lifecycles.
- **Names over comments:** Use short contextual domain names (canonical `router.ts`, `service.ts`, `contracts.ts`, `queries.ts`; no generic `utils`/`helpers`/`manager` buckets) and express conditions as named constants/predicates; write no explanatory comments (toolchain directives only).

## Verification & Done

- Run focused checks first. While they run, continue independent parts of the same task without changing what’s under test. If a run fails or stalls, isolate the cause before repeating a broad suite. Broaden coverage as risk or repository rules require. All required checks must pass on the final changes.
- Review your own diff against the spec and affected callers. Use the target repository's `review` skill if it has one.
- Done when every spec behavior holds end to end — including loading/empty/error-recovery, pagination, and permission states on UI slices, and every read/projection/export affected by a write or schema change — tests/types pass and review blockers are resolved. Stop here. Implementation alone does not authorize publishing or merging.
