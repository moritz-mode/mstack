---
name: land
description: Merge a specific pull request only with explicit authorization, then verify what reached the target branch and any automatic release.
---

# Land

Identify the exact change the user authorized, its destination and what a merge triggers. A passing build or a request for a readiness check isn't approval. If scope, authority or release impact is unclear, report readiness and stop.

Inspect the final diff. Verify the target is healthy, required checks and reviews cover this head, and no conflicts, holds or unresolved blockers remain. Don't bypass protections. If the change has moved beyond the approval, get a new decision.

Use the project's merge method with a guard that rejects a different head commit. If you can't pin the reviewed revision, hand off the merge. If the guard trips, recheck the new revision before proceeding.

Confirm the resulting commit on the target. If deployment follows automatically, look for that revision in the running release and check the affected behavior without writing data. Report merged, deployed and verified separately. If something fails, give the evidence and the safest recovery option. Don't start a separate rollout or rollback without permission.
