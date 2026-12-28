---
name: configure
description: Use when the user wants to set up or update the context files mstack skills use.
---

# Configure

Start with the work the user wants a skill to do. A question about setup calls for advice, not edits.

## Where to look

Follow the relevant skill’s current instructions. These are starting points, not a checklist:

- Personal Drive: `WRITE.md` for [writing voice and examples](../write/SKILL.md).
- Organization Drive: `PREPARE.md` for [briefing sources](../prepare/SKILL.md).
- Organization Drive root: `COORDINATE.md` for [role boundaries](../coordinate/SKILL.md), `ORGANIZE.md` for [where work goes](../organize/SKILL.md). Only a standing rule the owner set there grants permission.
- Target repository root: `TRIAGE.md` for [diagnosis and routing](../triage/SKILL.md), `TUNE.md` for [agent internals](../tune/SKILL.md).
- Reuse the repository’s `AGENTS.md` for [working conventions](../implement/SKILL.md) and `.github/PULL_REQUEST_TEMPLATE.md` for [PR structure](../submit/SKILL.md).

## Set up or update

Inspect only the authorized destination and relevant, authorized sources. An unreadable file isn’t a missing file. Compare existing guidance with verified facts. Link to the source of truth rather than maintaining a second copy.

On an explicit setup or update request, create needed files in that destination or patch just the missing or outdated sections. Preserve human edits. Skip empty templates and guesses. Ask only when the answer changes what’s safe or correct, such as a disputed rule or an unclear audience.

Keep secrets and identifying details out. Never move private material into a repository or shared space. Don’t sync scopes, publish, update skills or change settings or permissions.

Check that the skill can find its context and the links resolve. Report what changed and any gaps. Running again on the same inputs should change nothing.
