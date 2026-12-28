---
name: iterate
description: Use when the right result for a screen, prompt, rule or export is easier to judge through feedback than to specify upfront.
---

# Iterate

Shape a solution together in the tightest real feedback loop, seconds per turn, then harden it into one clean PR on sign-off. For a settled spec, use [implement](../implement/SKILL.md).

- **Start from real data.** Pick one to three real cases (a live screen, record, fixture or export) and show the starting point before editing. When a value looks wrong, check the data before blaming the code.
- **Stage edge cases quietly.** Add empty, long, missing, locked and error states to local dev data and check them before you ping. Use separate records. Don’t reset the database, restart the server or change what the user is looking at. Never touch production data.
- **One focused change per turn.** Skip full builds and broad suites between tweaks. Reply in one to three lines: what changed, before and after, and what to judge next.
- **Make every UI ping one click.** Check the preview yourself, then link straight to the happy path and each edge case, labeled with what to look for. Keep hot reload and the user’s open session intact.
- **For prompts and exports,** run the smallest harness over the same few cases each turn and report what got better or worse.
- **Guard scope.** If feedback opens a second PR’s worth of work, name the split and ask whether to ship the current slice first.

## Done

On sign-off, run the relevant checks and remove temporary data, fixtures and scripts. Keep a case as a test only if it protects against a real regression. Then use [submit](../submit/SKILL.md) for one clean PR.
