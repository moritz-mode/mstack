# Searching

Notes from earlier runs. They are starting points; prefer a better source when
you have one, and add what you learn.

## The order that works

1. **Wide pass.** One or two queries per source over the whole window, run in
   parallel, results cut down to date, who, and one line. This gives the list
   of candidates and costs little.
2. **Sort.** Mark each candidate: decides something, needs a check, or noise.
   Most are noise.
3. **Deep pass.** Only for the first two: read the transcript, the thread, the
   issue's comments, the Project in production.
4. **Cross-check.** Before calling something open, lost, or promised, look for
   its newest trace in a second source. Most false alarms die here.

Stop when a further query would only confirm what you have, or when the next
finding could not change the top five. Say where you stopped.

## What each source is good for

Use the sources you have permission to read. These are examples, not required integrations.

| Source | Good for | Weak at | How |
|---|---|---|---|
| Granola | promises, decisions, tone, du or Sie, price talk | exact wording in summaries | Meeting search and transcripts |
| Slack | what the team knows and decided, customer digests, weekly priorities | things said only in calls | Search messages or read a channel |
| Gmail | what we sent and owe outside, dates agreed in writing | internal state | Search the intended mailbox |
| Calendar | fixed points | calendars outside the connected account | List events in the target window |
| Linear | what is planned, due, stuck, and whose | promises never written down | Issues and milestones |
| GitHub | what shipped, what waits for review | why | PR search and details |
| Production | what a customer really did | what they think | Authorized read-only activity records |
| Google Drive | test projects, files the customer sent, offers and security papers | why they sent them; files that so far only came by mail | Search accessible shared drives |
| Attio, Notion, Drive | pipeline stage, documents sent | freshness | Search records and documents |

Composio slugs change: confirm the current tools and read the
schema before the first call in a run.

## Queries that carry any prep

Run these over the whole window (today to the end of the target, and the
run-up). `<from>` and `<to>` are the run-up; `<start>` and `<end>` are the target.

- **Granola, the single best query for "lost":**
  "List every commitment, promise,
  follow-up, and deadline from meetings between `<from>` and `<to>`. For each: who
  owes it, to whom, by when, and the meeting." Then a second one: "Which
  meetings between `<from>` and `<to>` mention a date between `<start>` and `<end>`?"
- **Slack:** `after:<date>` and, one query each:
  the user's mention, `"next week" OR "nächste Woche"`,
  `"bis Montag" OR "by Friday" OR deadline OR Frist`, `"melde mich" OR "follow
  up" OR "get back"`. Read the weekly priorities post and the
  newest customer digests in full; they are the team’s own
  list of what matters.
- **Gmail:** `in:sent after:<date>` for what we promised;
  `is:unread OR is:starred` and `in:inbox -in:sent older_than:3d` for what
  waits; a thread whose last message is the other side's question is open.
- **Calendar:** events between `<start>` and `<end>`. When only a different
  calendar is connected, rebuild fixed points from Granola ("upcoming" and
  "next meeting" mentions), Slack, and mail, and say so.
- **Linear:** issues assigned to the user in started states; issues with a
  due date in the window; issues In Progress or In Review not updated for seven
  days; active projects for goals and milestones.
- **GitHub:** open PRs where the user is a requested reviewer, and the user's
  own open PRs older than three days.
- **Production:** if authorized, check read-only activity around the relevant window.

## Queries for a counterpart

- **Granola:** Search across calls and check the cited meeting.
  For wording, numbers, and price talk, read the transcript rather than the summary.
  Ask Granola directly for du or Sie and compare it with the correspondence.
- **Slack:** search for the counterpart’s name and company:
  look for digests per call, weekly priorities, promises and buying criteria.
- **Gmail:** `from:<domain> OR to:<domain>`, newest first.
- **Person and company:** northdata.de and the Handelsregister give purpose,
  management, and name history; the customer's site may say nothing. A name
  match on LinkedIn or a register is not identity: report it as unverified and
  put it under "do not raise".
- **Our priorities:** active projects in Linear.

### Usage and problems

Use only authorized read-only sources. Say when logs and activity records stayed unread.
Map results down to the fields you need; raw rows run to tens of thousands of characters.

- Compare repeated UI actions with what actually changed to spot a feature
  that does nothing for the user.
- When people correct suggestions, compare each original value with the
  final value. Within each category, do corrections consistently go in
  the same direction?
- Read member join times against incident times before claiming the customer
  saw a problem.

## How deep, by example

- *A promise with a date* ("we send the answer by Wednesday"): read the
  transcript for the wording, then search sent mail and Slack after the call
  for the delivery. Two more calls, always worth it.
- *A stale issue*: read its comments and linked PR before calling it stuck. A
  merged PR with an open issue is bookkeeping, not risk.
- *A customer who went quiet*: check production activity. Quiet in mail and
  busy in the app is good news; quiet in both, with a trial ending, leads the
  briefing.
- *A meeting in the window with someone unknown*: one Granola and one mail query
  for the name. Do not start the full meeting prep unasked.
- *Twenty Slack hits for "next week"*: read the lines, open at most the three
  that name the user, a customer, or a date in the window.

## Gotchas

- Check which accounts Gmail and Calendar are using.
- Names arrive through speech-to-text.
  Resolve them against the team and the tools, and state the reading you chose.
- Granola returns free text, sometimes fenced; "success" can still mean no
  matching meeting.
- A summary is not a quote. Never put a number, a date, or a price in the
  answer from a summary alone.
