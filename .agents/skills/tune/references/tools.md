# Tools

- **Slim, searchable catalog.** Keep tool definitions minimal and discoverable
  so baseline context stays small and agents pull schemas only when needed.
- **Freedom for open goals.** Give agents the tools they may need for open
  goals; enforce hard boundaries in code and permissions instead of starving
  the toolkit.
- **Trained patterns.** Prefer interfaces models already know deeply—
  TypeScript, bash, SQL, standard CLIs—over bespoke mini-languages.
- **API-like naming.** Use clear, predictable, API-style names and shapes so
  models call tools right on the first try without recipes.
- **Compact outputs.** Return bounded summaries with handles to drill in
  instead of raw dumps so tool responses protect the smart zone.
- **Actionable errors.** Say what failed and what a valid next call looks like
  so the agent self-corrects in one turn instead of guessing.
- **Self-verification.** Expose cheap, objective checks (dry-runs, queries,
  tests, renders) so agents verify their own work before finishing.
