---
name: research
description: Research a topic, codebase area, bug, or customer/market case with parallel read-only scouts, yielding a show summary and grounded Markdown report. Use for "/research".
argument-hint: "What should we research, and for what purpose?"
---

# Research

**Intent.** Cross-source research fills a thread's smart zone fast and leaves context trapped in chat. Where available and authorized, delegate parallel read-only scouting to fast subagents, then synthesize into a crisp visual summary (`show`) for quick decisions plus one durable Markdown report for follow-up threads.

## Done

- **Visual summary in chat (`show`):** Lead with the verdict and what it changes. Add a concise visual (diagram, tree, table, or diff) when structure or comparisons benefit, and link the Markdown report—never paste it into chat.
- **Standalone Markdown report** (for multi-source or reusable research; skip for trivial direct lookups):
  - Header with date, scope, commit/data timestamp, and what was *not* checked.
  - Verdict first, then findings organized by theme (never by subagent).
  - Clear epistemic separation: **Observed** (verified directly with `file:line`, IDs, or primary links), **Inferred** (derived risk/hypothesis), and **Gap** (missing/unverified).
  - Contradictions across sources surfaced explicitly, followed by options/next steps matched to the lens (triage, architecture, audit, market).

## Approach

- **Slice cleanly, skip fan-out when small.** Frame the decision first; split into disjoint read-only slices (by layer, subsystem, or source) only when parallel reads genuinely help—skip subagents if a few direct reads suffice.
- **Compact scout contracts, critical synthesis.** Give each scout one sharp question, boundaries, and a citation-backed summary target (no raw dumps). Verify surprising or conflicting claims directly at the primary source before writing, pulling in `triage` only as needed.

## Limits

- **Strictly read-only** across repos, DB/production, Slack, and Linear unless the user explicitly asks otherwise.
- **Never fabricate or extrapolate;** log missing access or empty results as gaps.
- **Protect customer data:** scouts read only authorized customer files; keep customer-specific reports in the matching private workspace, never in repos, GitHub, or external channels.
- **Right location:** Write durable reports to an approved private location (`<YYYY-MM-DD>-<slug>.md`); keep scratch separate.

## Facts

See `tune` ([models.md](../tune/references/models.md)) for model selection.

- **Scouts:** Use fast models for broad exploration/tracing and stronger reasoning for tighter triage. Read-only scouts can share the working tree.
- **Synthesis stays in the main thread** (stronger taste/judgment model).
