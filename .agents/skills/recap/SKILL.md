---
name: recap
description: Use for a quick status check on this or a named thread (“/recap”, “catch me up”, “Hol mich ab”, “Wo stehen wir?”).
---

# Recap

Help the user decide in 15 seconds whether this work still matters.
Aim for about 45 words, not a progress report.

Read the named thread or the current one. In a busy Captain thread, follow
the active subject, not the whole portfolio. Find the original goal and the
latest human direction, including any hold.

Check what changed against the source of truth today: the actual document,
decision, live behavior or code. Did someone else take over, solve the
problem or make it irrelevant? A handoff or closed PR alone proves no fix.

For code, check whether the approach still fits the current base, even if
the diff applies cleanly. Check live CI and review on the PR head. When it
matters, distinguish built, merged, deployed and proven to work.

Lead with the outcome for people, in the user's language. If done or
obsolete, say why and stop. Otherwise say whether to continue or rethink,
what changed and what remains. If unsure, name the missing evidence.
Recommend **one** concrete next action or decision. Link decisive evidence
where useful. Skip the timeline and canned headings.

The recap is read-only. Don't publish, close, clean up, archive, rebase,
push or infer approval. If the user also orders an action, respect the
existing owner, holds, repo rules and grants. Use the relevant workflow
for that action (e.g. `/land` for merging).
