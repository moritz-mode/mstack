---
name: design
description: Propose the elegant solution to a problem, converge on open decisions, and record the agreed design as a spec when ready. Use for "/design".
argument-hint: "What should we design, or which issue should hold the spec?"
---

# Design & Spec

Find what the user is trying to achieve, converge on the elegant solution, and — once agreed — record it cleanly on Linear if authorized, otherwise in a draft so `/implement` can execute without guessing.

## 1. Design

1. **Intent:** State in 1–2 sentences what should be true when done, and why, using the repo's Vocabulary.
2. **Context:** Read the code and ADRs the intent touches; look facts up yourself.
3. **Propose:** Present one elegant solution — intent, target shape, and what it replaces/removes — using `show` wherever a flow, boundary, schema, or screen is clearer drawn than described. Name an alternative only for a real trade-off. Ask at most 3 open questions (each with your recommendation) whose answer would change the design; leave implementation details out.
4. **Converge:** Fold answers in and show what changed until agreed. Offer an ADR only for a decision that is hard to reverse, surprising without context, and a real trade-off.

## 2. Record as Spec (when settled or asked for a spec)

If a design decision is still missing, stop and settle it first. Otherwise:
- Map every decision to the module/concept that owns it (in Vocabulary terms, not brittle file paths).
- Pick the highest, fewest test **seams** (public interfaces where tests observe behavior). Internal test seams are your call; ask the user only when a seam changes a customer-visible behavior or public contract (API, MCP, export, schema).
- Record on the Linear issue if authorized, otherwise in a draft, with: **Problem**, **Solution** (with `show` when helpful), **Behaviors** (one verifiable line each), **Decisions**, **Seams**, and **Out of scope**.
