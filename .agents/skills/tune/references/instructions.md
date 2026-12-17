# Where should a rule live?

Start with a decision the agent actually got wrong. What information would have changed that decision?

| Failure | Better home for the fix |
| --- | --- |
| The agent never found the relevant task | A description in the words someone would use to ask for it |
| Two instructions disagree | One authoritative rule, with links from the places that need it |
| A detail matters only in an unusual case | A short pointer at the branch where the case becomes clear |
| A forbidden action succeeded | A permission check at the point of action |
| A technically valid result missed the point | A concrete acceptance check at the caller |

Write down the outcome and why it matters. Require a particular method only when changing it would break a real constraint. If the fact changes often, point to the place that can answer it today.

Try removing the old wording. Would a capable agent still know what counts as done and where to stop? If so, leave it out.
