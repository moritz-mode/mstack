# Improvements

Obvious, verifiable improvements only. Stay within the agreed area. Never invent product direction, new features or broad architectural rewrites.

Start with the evidence that something is wrong. Check recent changes and open work before taking it on. If someone is already fixing it, strengthen their evidence instead of starting a competing change.

Fix the structural cause when that’s in scope. If a check is slow, find out where the time goes. Running fewer checks might be faster while quietly losing the protection the user wanted. Compare the same workload before and after, including what it still catches.

If the real question is whether to give up that protection for speed, that’s a decision, not routine cleanup.
