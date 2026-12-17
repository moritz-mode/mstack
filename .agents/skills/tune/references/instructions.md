# Instructions

## Baseline and map

Every line loaded at session start competes for attention on runs that do not
need it. Keep baselines (`AGENTS.md`, `SKILL.md`) to broad context and a
clear map to single-source deeper material loaded on demand. When an agent
misses something, fix the map rather than pulling the content into the
baseline.

## Intent over rules

Write what the agent cannot work out on its own, and leave the path open:

- **Intent.** Goals and reasons: who needs this, what they want, and why.
- **Done.** How to recognize the outcome is reached—prefer pointing to a fast,
  objective check over writing a longer prompt.
- **Limits.** Hard guardrails where a mistake hurts (read-only systems, user
  approval, spend). Enforce true invariants in code or tool guards instead of
  prose alone.
- **Facts.** Unwritten local truths (accounts, channels, known traps), dated so
  the agent trusts a fresher source when it finds one.

Recipes and step-by-step procedures cap the next better model. Constrain the
*how* only when the method itself is an external requirement (legal,
irreversible, parsed by another system) and state why alongside it. Include
examples only when every run must match an exact shape; otherwise they anchor
models too narrowly.

Add prompt guidance only for failures seen in real runs, never for imagined
edge cases—and prune lines once newer models no longer need them. (This applies
to prompt rules; proactive security, privacy, and customer-safety invariants
still belong in deterministic code and hard limits.)
