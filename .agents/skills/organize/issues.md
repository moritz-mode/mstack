# Where work goes

Use the team’s existing places and conventions. Keep the working surface small enough to read.

## Sort open points

- **Broken behavior:** It worked before or was promised and does not work now. One issue per confirmed defect. Link any active fix.
- **Feature request:** The product never did this, however the request is phrased. Add the need to the existing feature issue so repeated requests show demand without duplicating work.
- **Idea:** If there’s no concrete problem yet, keep it only if someone will revisit it. A title may be enough.
- **Raw alert:** Check for actual impact. Link the confirmed problem to the original signal rather than copying a feed into the backlog.
- **Promise, follow-up or decision:** Put it where the person responsible will see it. A ticket about a bug doesn’t fulfill a promise to call back.

A source link helps prevent duplicates. Check what the issue actually covers: the same conversation can contain two unrelated problems.

## Issues and comments

**Titles.** Short and plain, naming the visible change or broken behavior. No audit codes, bundled “Fix X and also Y” titles or code symbols unless the failure itself is in code.

**Keep small issues small.** A few lines often suffice: short context or repro, then the desired behavior or done check. Name the actual viewport or broken string. Add short, labeled source links where safe, with a timestamp for a recording.

**Descriptions stay clean.** Keep the current problem and intended outcome in the description. Put useful updates in comments, not a running status diary. For a full spec, use [design](../design/SKILL.md).

## Projects and labels

Create a project only for a real area of work or a clear time-bound initiative. Name it plainly. Summarize what changes for users in one sentence, not a comma-separated feature list.

- **Goal:** What outcome ties these issues together?
- **Done when:** Which concrete checks would prove it?
- **Sources:** Where can someone verify the need?

Use existing labels when they help someone find or route work. Don’t imply that work is underway without an active owner.

## Shapes that work

Each is one shape, not the shape. These examples are fictional.

**One toggle instead of two buttons**

> Separate “List” and “Grid” controls look redundant. Replace them with one toggle beside the sort control.
> Done when switching views preserves the sort order and selection, including on narrow screens.
> Source: usability session, 11:48.

**Sidebar clips filenames at 1440px**

> Open the sidebar at 1440px. The file list shows `report…` for both files and hides their extensions. Make it possible to distinguish the two without opening either.

**Suggest defaults on new projects**

> New projects start with an empty schedule, so the first preview is blank. Offer a one-click start from the team defaults or a similar project.
