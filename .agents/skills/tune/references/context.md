# Context

- **One task per agent.** Separate tasks deserve their own agent; isolating
  one clear objective per run consistently beats packing multiple jobs into one
  context.
- **Smart zone.** Keep context per task low—load bounded slices on demand
  instead of dumping whole documents, logs, or catalogs upfront, and hand
  subagents clean, self-contained briefs.
- **Stable prefix.** Keep static instructions and tool definitions fixed at the
  front and append dynamic state at the end so prompt caching stays intact and
  cost and latency stay low.
