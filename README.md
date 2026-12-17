# mstack

My shortcuts for working with coding agents. I like to start with one awkward example. Say I delete a note on my phone while my laptop is offline. Tomorrow I open the laptop. **Does the note come back?**

Here's how I'd use the skills on that problem. Pick the one that answers your question. There's no required sequence.

| Skill | What I'd ask |
| --- | --- |
| [catch-up](.agents/skills/catch-up/SKILL.md) | We looked at this last month. Is it still a problem? |
| [prepare](.agents/skills/prepare/SKILL.md) | We're demoing offline sync on Friday. What did we promise to show, and what could stop us? |
| [writing](.agents/skills/writing/SKILL.md) | Turn my demo notes into a short team update. Make it clear which offline case we haven't tested. |
| [takeover](.agents/skills/takeover/SKILL.md) | Pick up the existing fix and finish the offline test. Keep the other changes intact. |
| [triage](.agents/skills/triage/SKILL.md) | Sync errors spiked overnight. Are edits still going missing, or did the retries work? |
| [research](.agents/skills/research/SKILL.md) | Can an old laptop actually bring a note back? Find the write that does it. |
| [show-me](.agents/skills/show-me/SKILL.md) | Put the phone, server and laptop side by side. Where do they disagree? |
| [min-max](.agents/skills/min-max/SKILL.md) | Compare a fix we could make today with the sync design we'd choose from scratch. |
| [oracle](.agents/skills/oracle/SKILL.md) | Get a fresh opinion on whether we can ever forget a deletion. |
| [design](.agents/skills/design/SKILL.md) | Decide what happens if I edited the note offline. Give me examples I can test. |
| [iterate](.agents/skills/iterate/SKILL.md) | Try a quieter way to offer recovery. Show me the same conflict each time. |
| [implement](.agents/skills/implement/SKILL.md) | Keep the offline edit in recovery without restoring the deleted note. Prove it survives a restart. |
| [review](.agents/skills/review/SKILL.md) | Check whether an older client can still undo the fix. |
| [pr](.agents/skills/pr/SKILL.md) | Open a pull request with the two-device repro and work through the feedback. Leave it open. |
| [land](.agents/skills/land/SKILL.md) | Merge the approved sync PR if the checks pass. Tell me which build is live. |
| [retro](.agents/skills/retro/SKILL.md) | Why did we spend an hour testing with two devices that were both online? |
| [working-with-agents](.agents/skills/working-with-agents/SKILL.md) | Make the offline test easy for the next agent to find. What instructions can we delete? |

I use **min-max** to see how far apart the options are, **oracle** to challenge an assumption, and **design** to pick a behavior. If I need to see it to decide, I **iterate**. Once I can say what should pass, I **implement**.

Coming back after a break? **catch-up** gives you a read-only verdict. **takeover** picks up the work you asked to continue.

## Install one or all

Download and unpack this repo. From its root, in a POSIX shell, set `dest` to a skills directory your agent reads. This example installs only `review`. For all of them, replace `.agents/skills/review` in the loop with `.agents/skills/*`.

```sh
dest="$HOME/.agents/skills"
mkdir -p "$dest" &&
for src in .agents/skills/review; do
  target="$dest/${src##*/}"
  if mkdir "$target"; then
    cp "$src/SKILL.md" "$target/"
  fi
done
```

An existing folder gets a `mkdir` error and stays untouched. No package manager or plugins required. Reload your agent's skills, then try `/review` if it supports slash commands. Otherwise ask by name or give it the relevant `SKILL.md` directly.

Each skill works on its own. A second model helps with independent advice; without one you can still get a self-check. No browser? Ask for a state table instead of a screenshot. The files grant no access or permission. A review doesn't post comments, a PR stops before merge, and landing needs explicit approval.

Inspiration for `catch-up` and `takeover`: [t3dotgg/tstack](https://github.com/t3dotgg/tstack/tree/b4260d887cf22bd26617cdf86847138577d46414/skills).
