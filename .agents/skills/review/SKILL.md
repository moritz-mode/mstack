---
name: review
description: Inspect a proposed change for concrete failures, missed requirements and unintended effects without editing or posting a review.
---

# Review

Read the request before the diff. What must change, and what would be a nasty surprise if it did?

Follow a changed value past the edited lines to a real caller. Try to break the author's assumptions with an old record, a repeated request or a different permission level. If a test expectation moved, check it against the intended behavior rather than trusting the new output.

For each defect, name the triggering input, the line that makes it fail and the consequence. Point to the change that would prevent it. Put the most harmful failure first. Keep an unverified suspicion separate from a demonstrated bug.

If nothing blocks the change, say so and name the important path you couldn't check, if any. Skip taste disputes and automated formatting advice. Return the review privately; don't edit files, submit a verdict or merge.
