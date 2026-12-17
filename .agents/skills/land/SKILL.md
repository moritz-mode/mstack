---
name: land
description: Use when the user explicitly authorizes merging a specific pull request or set of changes.
argument-hint: "PR number"
---

Check the target repository’s `AGENTS.md` for landing instructions when available. Verify what merging to `main` releases and which protections apply. Local guidance does not grant approval.

## Intent

Ship an approved PR to `main` cleanly and quickly—fixing real
blockers without stalling on nits—and confirm production holds.

## Limits

- **A go covers the work it was given for:** one PR, a named series, or a
  whole plan. “Land all” and “land all changes” cover [all actionable work in the thread up to that message](../implement/SKILL.md#thread-wide-scope), not just the last PR. Land each of its PRs when the gate
  passes and never re-ask per PR. Without a go, ask once for all the work
  that remains.
- **`land cutover`** follows the [migration and removal checks](../clean/references/code.md#cutover). Approval for the named series covers both PRs; approval for one covers only that PR. Apply the repository’s gates to each.
- **Pause only on surprises.** Stop and ask (change, risk, recommendation)
  only when landing uncovers unapproved risk: broad production-data or
  migration impact, a conflict resolution or rollout cleanup that drops or
  reverts a recent human-directed change, or an open product or reviewer
  decision.
- **Stop the line on a red `main`.** Stop if the latest completed CI run on
  `main` failed, a newer run is already failing, a production deploy failed
  or the production health endpoint is unhealthy. The only exception is
  a PR explicitly authorized to fix that failure through the
  repository’s documented repair process. Cite the failing run and jobs or
  equivalent evidence. Unrelated failures still block.
- **No production writes** during post-deploy verification without approval.

## How a PR lands

1. **Ready the PR.** Start with [implement](../implement/SKILL.md) for unfinished work, then [submit](../submit/SKILL.md) for PR readiness. Skip completed stages. If the PR is ready, go straight to the merge checks.
   Reuse the existing PR; open one only if needed and authorized. Fix real blockers
   (bugs, data or security risk, red required checks, open human requests)
   bundled in one commit and push. Nits do not block landing or justify
   another CI round: leave a brief reasoned reply (or a Linear follow-up link
   when worth tracking) and resolve addressed bot threads yourself.
2. **Merge `main` only when needed.** A repair branch must include the current
   `origin/main`. Otherwise merge it in only on conflict or overlapping
   changes. Never force-push when squash-merging; a needless merge only
   restarts CI. On conflicts, keep both intents; where they exclude
   each other, stop and ask before discarding either change.
3. **Gate and merge.** Confirm the PR is open, ready and conflict-free, and
   its own required checks passed on the reviewed head. Run the repository’s
   merge gate if present and stop if it fails. `main` must be green except
   for the authorized repair above, which requires the repository’s gate
   to pass in repair mode on that same head.
   Read the final diff if fixes or merges changed it, then run
   the approved merge method pinned to the reviewed head (for squash on GitHub,
   `gh pr merge <number> --squash --match-head-commit <sha>`). Confirm linked `Closes` issues reached Done.
4. **Verify the release (scaled to risk).**
   - **No production app code changed** (docs, skills, tests, or CI scripts
     only; deploy skipped or runtime unaffected): done after merge and issue
     check.
   - **Standard app PR:** confirm production serves the merge commit or a
     newer descendant. Wait for the deploy and its release gate, then check production health. On a
     failure, give the owner the actual error; unconfirmed is not necessarily
     unpromoted. Re-post, rerun, or promote by hand only on explicit approval.
   - **Production-risk PR** (has a `## Rollout` section, or touches
     migrations, auth, billing, workflows, or core calculations): also inspect
     recent production errors, run the read-only rollout or user-path check
     and report the verification safely on the PR if authorized.

## Done

The PR is merged on a gated head, linked issues reflect it, and—where
production deployed—the release holds (or the user has evidence and a revert
recommendation). Report concisely what landed.
