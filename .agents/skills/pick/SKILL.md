---
name: pick
description: Use when choosing between LLMs for a task.
---

# Pick

What matters most for this task? Weigh the [six criteria](references/models.md) against the deadline and the cost of a mistake. Consider only available, authorized models. Respect the user's choice and the caller's constraints; flag conflicts instead of silently switching.

Recommend a model and name the trade-off that decided it. If the options or evidence are missing, describe the profile you need instead of inventing a model or benchmark. A recommendation doesn't authorize settings changes.

## December 2026 comparison

Rough subjective estimates, not benchmarks or measured spend. Traits: 1–5 (5 strongest). Cost per completed task: `$` low to `$$$$$` high. Adjust for the actual task.

| Model | Knowledge | Following | Stickiness | Wisdom & Taste | Speed | Cost |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| GPT 6.3 Astra (`openai/gpt-6.3-astra`) | 5 | 5 | 5 | 4 | 4 | `$$$$` |
| GPT Sol (`openai/gpt-6.2-sol`) | 3 | 5 | 5 | 2 | 5 | `$$$` |
| GPT Terra (`openai/gpt-6.1-terra`) | 3 | 5 | 3 | 2 | 5 | `$$` |
| Claude Fable (`anthropic/claude-fable-5-2`) | 5 | 5 | 5 | 5 | 2 | `$$$$$` |
| Claude Opus (`anthropic/claude-opus-5-5`) | 5 | 5 | 4 | 5 | 3 | `$$$$` |
| Claude Sonnet (`anthropic/claude-sonnet-5-5`) | 3 | 5 | 4 | 4 | 5 | `$$$` |
| Gemini Neon (`google/gemini-4-neon`) | 5 | 3 | 3 | 5 | 3 | `$$$$` |
| Gemini Hydrogen (`google/gemini-4-hydrogen`) | 3 | 3 | 3 | 3 | 5 | `$$` |
| GPT Luna (`openai/gpt-6-luna`) | 1 | 3 | 2 | 1 | 5 | `$` |
| Claude Haiku (`anthropic/claude-haiku-5-5`) | 1 | 3 | 1 | 1 | 5 | `$` |
