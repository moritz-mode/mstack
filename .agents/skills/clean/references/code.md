# Code

Run a representative case through a real caller. Follow the value from input to decision to observable result. Where does one change require several edits to stay correct?

Give each fact one owner. Derive what you can instead of keeping copies in sync. Before removing a branch, check older callers and saved data. Before combining checks, ask what can bypass each one. A disabled control can't enforce a server permission.

Migrate affected callers safely. Once nothing depends on the old path, remove it along with its adapters, flags and bookkeeping. Moving the same coordination behind a helper doesn't simplify it.

Test through the caller again. Compare outputs, side effects and failure behavior. Name the rule that can now change in one place, even if the diff grew.

## Cutover

Use this only when the user requests `clean cutover` or `land cutover`, not when they mention it or ask how it works. Retire the named legacy path without lasting backward compatibility. The keyword grants no extra permission to delete data or write to production.

When components deploy independently, plan for two PRs:

1. **Migrate.** Move stored data, readers and writers to the new path. Keep compatibility only where the transition needs it.
2. **Remove.** Before the second PR, verify the new path is in use, all needed data was preserved and no active caller, including external clients, needs the old path. A merge alone proves none of this.

Use one PR only if you can prove the switch is safe and atomic for all data and callers. If a dependency or data migration is unverified, stop before removal. Remove only the obsolete columns, API contracts, aliases and shims in scope, then verify the data and behavior through real callers.
