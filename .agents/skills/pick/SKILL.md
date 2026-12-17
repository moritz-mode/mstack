---
name: pick
description: Use when the user wants a model recommendation or a task needs routing to a model.
---

# Pick

What matters most for this task? Weigh the [six criteria](references/models.md) against the deadline and the cost of a mistake. Consider only available, authorized models. Respect the user's choice and the caller's constraints; flag conflicts instead of silently switching.

Recommend a model and name the trade-off that decided it. If the options or evidence are missing, describe the profile you need instead of inventing a model or benchmark. A recommendation doesn't authorize settings changes.

## December 2026 comparison

Subjective snapshot, not a benchmark. `●` low · `●●` solid · `●●●` standout · `—` not rated.

| Model | Knowledge | Following | Stickiness | Wisdom & Taste | Speed |
| --- | :---: | :---: | :---: | :---: | :---: |
| GPT 6.3 Astra (`openai/gpt-6.3-astra`) | — | — | — | — | — |
| GPT Sol (`openai/gpt-6.2-sol`) | ●● | ●●● | ●●● | ● | ●●● |
| GPT Terra (`openai/gpt-6.1-terra`) | ●● | ●●● | ●● | ● | ●●● |
| Claude Fable (`anthropic/claude-fable-5-2`) | ●●● | ●●● | ●●● | ●●● | ● |
| Claude Opus (`anthropic/claude-opus-5-5`) | ●●● | ●●● | ●● | ●●● | ●● |
| Claude Sonnet (`anthropic/claude-sonnet-5-5`) | ●● | ●●● | ●● | ●● | ●●● |
| Gemini Neon (`google/gemini-4-neon`) | ●●● | ●● | ●● | ●●● | ●● |
| Gemini Hydrogen (`google/gemini-4-hydrogen`) | ●● | ●● | ●● | ●● | ●●● |
| GPT Luna / Claude Haiku (`openai/gpt-6-luna`, `anthropic/claude-haiku-5-5`) | ● | ●● | ● | ● | ●●● |
