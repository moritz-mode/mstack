# Make a call easy to get right

Replay the first failed interaction with harmless inputs. Fix the point where the agent first had to guess.

**Finding the action.** Can someone distinguish reading, previewing and applying a change from the names alone? Use one term for the same object across actions.

**Supplying inputs.** Carry an unambiguous identifier from lookup to the next call. Reject incompatible inputs before doing work. A refusal should distinguish missing access from an invalid request without exposing private data.

**Interpreting results.** Distinguish no matches from an incomplete search. Return enough to choose the next step, including how to get the next page or inspect one record.

**Knowing whether it worked.** Separate acceptance from completion. After an interrupted write, provide a way to check its outcome before retrying. Enforce permissions and duplicate protection where the action happens.

Test a success, an empty result and a failure. Can the agent tell what changed and whether another attempt is safe?
