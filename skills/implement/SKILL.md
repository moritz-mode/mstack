---
name: implement
description: Build an agreed change or fix a reproducible defect and verify the result through a caller that depends on it.
---

# Implement

Translate the request into a before and after someone can observe. For a bug, reproduce it first. Get a check to fail for the right reason: an empty result is useful evidence only if the input actually reached the feature.

Follow the failing case to the decision that caused it. Give the rule one obvious home, named for the thing it governs. A reader looking for how expiry works should find it in the code that decides what's expired.

Change that decision and check its other callers. Preserve existing work and account for saved data and older clients. If the fix requires a new product choice or a destructive step, surface it before acting.

Replay the failure and a nearby case that should stay unchanged. Run the relevant project checks and read the final diff. Report the observable result and any untested boundary. Leave publication and merging to separate requests.
