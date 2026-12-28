---
name: land
description: Use when a pull request or set of changes should be merged, on the user's go or under a standing rule the owner set.
argument-hint: "PR number"
---

# Land

Ship an approved PR to `main` quickly, fixing real blockers without stalling on nits, and confirm production holds.

Check the target repository’s `AGENTS.md` for landing instructions, what merging releases and which protections apply.

## What counts as approval

- **The user’s go** covers the work it was given for: one PR, a named series or a whole plan. “Land all” covers [all actionable work in the thread](../implement/SKILL.md#thread-wide-scope). Never re-ask per PR.
- **A standing rule the owner set** counts the same for the work it describes, including repairs of a red `main` if it says so. It can live in the repository’s instructions or the organization’s. A rule added by the PR itself doesn’t count.
- Without either, ask once for all the work that remains. An explicit hold always wins.

**Pause on surprises.** Ask, with the change, the risk and your recommendation, only when landing uncovers a risk the approval doesn’t cover: broad impact on production data, dropping or reverting a person’s recent change, or an open product or reviewer decision.

## Limits

- **Stop the line on a red `main`**, a failed production deploy or an unhealthy production. The only exception is an approved PR that repairs that failure through the repository’s documented process. Name the failing run. Unrelated failures still block.
- **No production writes** without approval for that write. Re-posting, rerunning or promoting a release by hand needs it too.
- **`land cutover`** follows the [migration and removal checks](../clean/references/code.md#cutover). Approval for one PR of the pair doesn’t cover the other.

## Merge and verify

1. Finish what’s missing with [submit](../submit/SKILL.md). Fix real blockers (bugs, data or security risk, red required checks, open human requests) in one push. Nits get a short reply or a follow-up, not another CI round.
2. Merge `main` in only for conflicts, overlapping changes or a repair. On conflicts, keep both intents; if they exclude each other, ask. Never force-push when squash-merging.
3. Run the repository’s merge gate if it has one and stop if it fails. Merge the exact head you reviewed, on GitHub with `gh pr merge <number> --squash --match-head-commit <sha>` or the repository’s own method.
4. Scale the release check to risk:
   - **No app code changed:** done after the merge.
   - **App code:** confirm production serves the merge commit or a newer one and is healthy.
   - **Migrations, auth, billing, background workflows, core calculations or a `## Rollout` section:** also inspect recent production errors and run the read-only rollout check.

## Done

The PR is merged on a gated head, linked issues are closed and the release holds. If it doesn’t, the user has the actual error and a revert recommendation.
