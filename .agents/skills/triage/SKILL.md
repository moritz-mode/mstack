---
name: triage
description: Assess an alert, exception, bug report or incoming request to decide how urgent it is and whether it needs new work.
---

# Triage

Who is blocked right now? Follow one reported failure to the original event and its outcome. Count affected operations, not log lines. Ten errors might be ten retries of one save.

Check the same path again using recent evidence. Ongoing failures across users may mean an outage. Successful saves after a spike support recovery, but check whether earlier edits are still missing. Silence alone proves neither.

Compare the observed result with the agreed behavior. A mismatch is a bug. If the system did what was intended, describe what the request would change.

Look for existing work with the same trigger and outcome. Point to a match rather than proposing another ticket. A duplicate can still reveal wider impact.

Lead with urgency and impact. Cite the evidence safely and recommend one next step. If you can't tell what happened, name the missing observation that would settle it.

Keep private details out of the brief. Triage is read-only: don't notify anyone, file issues, rerun jobs, change live data or merge.
