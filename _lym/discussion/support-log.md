# Support log — full-triage-agent

## Interview

Autonomous mode: no operator interview.

### Turn 1 — exploration

Read the board entry, the `autonomy` project, `full-knock-off` (done), `slack-action-lines-only` and `spawn-fits-window`, and `lym loom peers`.
No `Decision for full-triage-agent:` note stands.
Four research subagents reported on the dobby's triage line, the cold agents' launch paths, the settlement table and `triage_skip`, and how notes become tasks.
Findings that shaped the design:

- `triage_skip` already exists on notes, settable by any session through `lym board upsert`, and the dobby already leaves a skipped note out at `full`; the entry's flag needs no new field.
- The piecer (commit `1946d5254`) is the cold-agent template: per-stop start, `beam.piecer` model key, verdict file, `lym-settle` event, hand-on line to the orch.
- The seating table in `role-autonomy.md` already reads "you, until a triage agent takes it" for triage.
- `checkTaskCreation` refuses task creation by any strand carrying a slug under a non-orch role, so the triage strand needs a named pass.
- The intake guard already judges a cold strand's net change against a record naming the strand and its listing.

### Turn 2 — design

Each question settled as an auto-pick; see the ledger.

### Turn 3 — lens review

Six forks returned reports: interactions, existing-paths, bound-breaker, walkthrough, board-scope, leanness.
Duplicates merged; each line names its lenses.

- walkthrough BLOCKING + interactions MEDIUM: the guard refused the merge's edit of the kept note and the promote lacked a profile — fixed: D4 and D5 make a task in one create write, a `merge` or `upsert` turning the kept note into a darn task.
- bound-breaker BLOCKING: the agent could release a draft the orch made — fixed: D5 allows a release only of the task the same write creates.
- bound-breaker MEDIUM: net change cannot tell a merge from a bare remove — fixed: D5 allows a remove only in a write that creates a task from a listed note.
- walkthrough MEDIUM: clearing a project then releasing passed the bound — fixed: D5 refuses a project cleared or set to one no removed note had.
- interactions MEDIUM: notes marked seen at the start could be lost after bounded hand-on retries — fixed: D1 marks them only at a settle or a posted hand-on, and D6 retries the hand-on each tick until it posts.
- existing-paths, bound-breaker MEDIUM + walkthrough LOW: a held line cleared `LineOwed` — fixed: D1 keeps it.
- existing-paths MEDIUM: `PATTERN-engine-parity` not named for the new role — fixed: added to Constraints.
- board-scope MEDIUM (decision): the operator's "orch keeps `depends_on`" against the agent setting it — kept D4, put to the parent under Open risks with the recommended reading.
- board-scope LOW: "fitted model" may mean per note type — rejected: a line mixes types and one agent takes it; ledger Q1.
- interactions, walkthrough LOW: the hand-on re-listed skipped notes — fixed: D6 re-renders over notes `covered()` still selects.
- interactions LOW + leanness note: settle prefix too close to `[dobby triage]` — fixed: `[dobby triage-agent]`, named in D7.
- bound-breaker LOW: hand-on line hides what the agent already did — fixed: D6 names tasks made and notes removed.
- bound-breaker LOW: skip could overwrite an operator's reason — fixed: D5 sets it only on an empty reason.
- bound-breaker LOW: a note parked after listing could be promoted — fixed: D4 skips it, D5 refuses it.
- existing-paths LOW: conclusion inside the triage step stalls during an adopt hold — fixed: D6 puts it in a step of its own.
- existing-paths LOW: clearing a skip brings a note back late — fixed: D7 says when it comes back.
- existing-paths LOW: no `triage` event at the start — fixed: D1 records it.
- leanness MEDIUM: Notes for the plan writer duplicated `relevant.md` and D3 — fixed: section cut.
- leanness MEDIUM: the open risk restated D5's bound — fixed: cut; Open risks now holds the parent question.
- leanness LOW: D2's rejected-alternative sentence — fixed: cut.
- leanness LOW: auto-mode bullets restating D2, D4, D5 — fixed: cut.
- leanness LOW: generic PATTERN bullets in Constraints — fixed: cut, the task-specific ones kept.
- leanness LOW: Scope's In list restates the decisions — rejected: it is the scope boundary the plan writer reads first.

## Rejected alternatives

- Flip `darn-from-triage` to `lym` at `full`: `triageLine` reads its ask from that row, so a hand-on line would ask the orch for proposals at `full`.
- One model key per note type: a line mixes bug, enhancement and feature notes, and one agent takes the whole line.
- One triage agent per note or per bundle: bundling is the agent's job, so it needs the whole line; parallel agents could bundle the same note.
- Let the agent release a task through its project: a project release releases every draft member, a call across runs the orch keeps.
- Leave the guard to prompt rules: the entry asks for a board guard, and a merge or promote outside the line could not be undone cheaply.
- A Go-computed `depends_on`: the rule exists as orch text the agent can apply, and the orch overrides through the digest; moving it to Go widens the task past its entry.

## Review rounds

- Round 1: F1 fixed by having the board pass the triage strand's created slug as released (path a), which keeps D4's one-write release;
  F2, F3, F4, F5, F7, F8 and F9 fixed as proposed, F3 without a `created` allowance since `replayFields` does not compare it;
  F6 (who sets `depends_on` and releases) held for the parent.

## Question ledger

- Q1 (auto-pick): which model by default? — `sonnet` through one key `beam.triage_agent`; a batch needs grouping and buildability judgment past Haiku's single stop.
- Q2 (auto-pick): one agent per line or several? — one per dobby at a time; later lines wait while it runs.
- Q3 (auto-pick, open to the parent): does the agent set `depends_on`? — yes, by the module-label rule in the write that makes the task; the operator's "orch keeps `depends_on`" read as override through the digest; raised under Open risks.
- Q4 (auto-pick): may the agent release a task in a live project? — no; it stays draft for the orch's pass.
- Q5 (auto-pick): bundled-fixes project placement? — left to the orch; the guard cannot read the heddle rule naming that project.
- Q6 (auto-pick): what marks an agent's skip apart from an operator's? — the reason opens `triage agent <date>:`.
- Q7 (auto-pick): context cap on launch? — none; the 100k cap was set for Haiku workers.
- Q8 (auto-pick): deadline default? — 20 minutes, floor 1, twice the piecer's for a batch.
