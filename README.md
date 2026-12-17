# mstack

Skills explain why a task matters and how to approach it. Local Markdown files define what applies: facts, rules and sources.

When a skill names a context file, read it only in the indicated personal, organization or project location if authorized. Keep private details out of this public repo.

## Get oriented

- [recap](.agents/skills/recap/SKILL.md) — Check what still needs attention without changing anything.
- [resume](.agents/skills/resume/SKILL.md) — Continue authorized work without overwriting earlier contributions.
- [prepare](.agents/skills/prepare/SKILL.md) — Identify commitments, risks and decisions ahead of an event or deadline.
- [organize](.agents/skills/organize/SKILL.md) — Decide which loose ends to track and give each one a home.
- [research](.agents/skills/research/SKILL.md) — Answer a question with evidence from multiple sources.
- [triage](.agents/skills/triage/SKILL.md) — Assess a report using the project's `TRIAGE.md`.

## Choose a direction

- [sharpen](.agents/skills/sharpen/SKILL.md) — Find the central point or question in a tangled thought.
- [rethink](.agents/skills/rethink/SKILL.md) — Challenge assumptions and explore different ways to reach the goal.
- [contrast](.agents/skills/contrast/SKILL.md) — Compare a minimal fix with a redesign.
- [consult](.agents/skills/consult/SKILL.md) — Seek a second opinion on a decision.
- [design](.agents/skills/design/SKILL.md) — Turn an open question into a testable plan.

## Build and refine

- [coordinate](.agents/skills/coordinate/SKILL.md) — Bring work across people or agents to one verified outcome.
- [implement](.agents/skills/implement/SKILL.md) — Build and verify an agreed change.
- [iterate](.agents/skills/iterate/SKILL.md) — Refine a result through short feedback rounds.
- [clean](.agents/skills/clean/SKILL.md) — Make code, interfaces or text easier to understand, use or change within the chosen approach.

## Review and ship

- [submit](.agents/skills/submit/SKILL.md) — Build and verify any remaining work, then get the pull request ready without merging.
- [land](.agents/skills/land/SKILL.md) — Merge with explicit approval and verify the result.

## Explain and communicate

- [show](.agents/skills/show/SKILL.md) — Explain a flow or change visually.
- [write](.agents/skills/write/SKILL.md) — Draft a message in your voice for its intended audience.
- [teach](.agents/skills/teach/SKILL.md) — Set a learning goal, demonstrate one move and coach the first attempt.

## Improve agent work

- [configure](.agents/skills/configure/SKILL.md) — Set up or update the context files mstack skills use.
- [pick](.agents/skills/pick/SKILL.md) — Choose a model for the task, constraints and budget.
- [reflect](.agents/skills/reflect/SKILL.md) — Learn from mistakes in a past run.
- [tune](.agents/skills/tune/SKILL.md) — Improve the agent's instructions, skills or tools.

## Skill conventions

### Naming

I use one short, lowercase English verb that tells the agent what to do. Pick a precise, everyday word, not a topic or role. `teach`, not `learn`: the agent teaches, the user learns.

The command, folder and frontmatter `name` all match.

### When to use

Start `description` with “Use when” and name the user's intent or the situation in one short sentence. Include distinctive phrases only when they help. No exact match is required.

The model can choose any skill from context, and you can invoke it by name. Selecting a skill grants no permission to act.

---

Inspiration for `recap` and `resume`: [t3dotgg/tstack](https://github.com/t3dotgg/tstack/tree/b4260d887cf22bd26617cdf86847138577d46414/skills). For `show`: [HumanLayer](https://www.humanlayer.com/blog/show-me-skill).
