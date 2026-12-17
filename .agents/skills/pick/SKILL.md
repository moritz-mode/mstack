---
name: pick
description: Use when the user wants a model recommendation or a task needs routing to a model.
---

# Pick

What matters most for this task, and what would a mistake cost? Start with models available and authorized for the work and its data. Respect the caller's constraints and the user's current choice. If they conflict, say why rather than silently switching.

Start with the task in the [December 2026 shortlist](references/catalog.md). These are subjective preferences, not a live model list:

- **Exploration and research:** GPT Terra or Gemini Hydrogen. For high-volume extraction, GPT Luna or Claude Haiku.
- **Implementation:** Claude Sonnet for everyday work, Claude Opus when craft and judgment matter most.
- **Review and triage:** GPT Sol for speed, GPT Astra for the hardest bugs and deep reviews.
- **Architecture and planning:** Claude Fable for hard judgment, Claude Opus for planning, Gemini Neon for a second opinion.

Use the [six criteria](references/models.md) to weigh the options available today. Current constraints, deadlines and verified rates take precedence over the snapshot.

Recommend a model and name the trade-off that decided it. Count retries and review time against the budget. If the options or evidence are missing, describe the profile you need instead of inventing a model or benchmark. A recommendation doesn't authorize settings changes.
