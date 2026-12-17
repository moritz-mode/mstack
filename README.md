# mstack

My skills for coding agents. Use them individually or together.

## Pick up work

- [recap](.agents/skills/recap/SKILL.md) — Check what still needs attention without changing anything.
- [resume](.agents/skills/resume/SKILL.md) — Continue authorized work without overwriting earlier contributions.

## Investigate and compare

- [research](.agents/skills/research/SKILL.md) — Answer a question with evidence from multiple sources.
- [triage](.agents/skills/triage/SKILL.md) — Assess a report using the project's `TRIAGE.md`.
- [show](.agents/skills/show/SKILL.md) — Explain a flow or change visually.
- [contrast](.agents/skills/contrast/SKILL.md) — Compare a minimal fix with a redesign.
- [rethink](.agents/skills/rethink/SKILL.md) — Question whether the current approach fits the goal.
- [consult](.agents/skills/consult/SKILL.md) — Seek a second opinion on a decision.

## Build and ship

- [design](.agents/skills/design/SKILL.md) — Turn an open question into a testable plan.
- [implement](.agents/skills/implement/SKILL.md) — Build and verify an agreed change.
- [iterate](.agents/skills/iterate/SKILL.md) — Refine a result through short feedback rounds.
- [prune](.agents/skills/prune/SKILL.md) — Simplify code, interfaces or text while preserving what matters.
- [review](.agents/skills/review/SKILL.md) — Check a change for defects and missed requirements.
- [pr](.agents/skills/pr/SKILL.md) — Open or update a pull request without merging.
- [land](.agents/skills/land/SKILL.md) — Merge with explicit approval and verify the result.

## Prepare and communicate

- [prepare](.agents/skills/prepare/SKILL.md) — Identify commitments, risks and decisions ahead of an event or deadline.
- [write](.agents/skills/write/SKILL.md) — Draft a message in your voice for its intended audience.

## Improve future runs

- [reflect](.agents/skills/reflect/SKILL.md) — Learn from mistakes in a past run.
- [tune](.agents/skills/tune/SKILL.md) — Improve the agent's instructions, skills or tools.

## Install one or all

From the repo root, set `dest` to your agent's skills directory. Run this in a POSIX shell for `review`, or replace `.agents/skills/review` with `.agents/skills/*` for all skills.

```sh
dest="$HOME/.agents/skills"
mkdir -p "$dest" &&
for src in .agents/skills/review; do
  target="$dest/${src##*/}"
  if mkdir "$target"; then
    cp -R "$src/." "$target/"
  fi
done
```

Existing folders trigger a `mkdir` error and stay untouched. Keep each skill's folder intact so its reference links work. Reload your agent's skills, then ask by name.

Inspiration for `recap` and `resume`: [t3dotgg/tstack](https://github.com/t3dotgg/tstack/tree/b4260d887cf22bd26617cdf86847138577d46414/skills).
