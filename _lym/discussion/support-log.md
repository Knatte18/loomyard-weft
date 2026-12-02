# Support log — intake-under-full-autonomy

## Interview

The session ran autonomously, so no operator answered; every pick below is an auto-pick recorded in the question ledger.

### Turn 1 — reading the task and its history

- Read the board entry, the board list, the `self-healing-autonomy` and `fix-wave` projects, and `lym loom peers`.
  No `Decision for intake-under-full-autonomy:` note exists.
- Read D10 to D16 of `full-autonomy-dobby-check`'s record from the records history before the commit "Drop automatic intake and triage (D10-D16)".
  That draft rebuilt provenance from issue numbers on every triage pass and needed a large board allowlist, and its Discussion circled three rounds on outsider text reaching a started task.
- Three explore subagents answered: how intake and board-tidy work today; the dobby's loop, state, config and notices; and where events happen and where a hub-wide file can live.

### Turn 2 — design picks

- Provenance: the entry's proposal, intake taking only the operator's and selfreport's issues, holds because both are filed under githubclient's token login.
  Trust is one login comparison over the issue and its comments (D1), so the dobby's automatic intake never carries outsider text.
  The operator's own `lym board intake start` still takes every issue, so an `outsider_text` mark written with the text keeps those notes out of automatic triage (D5).
- Intake agent: follows board-tidy's dobby-spawned shape; the verb and the dobby share one package and one record (D2 to D4).
- Triage trigger: the dobby lists bug notes after each interval's intake or listing and when a note comes due by age; the orch bundles (D6, D7).
- Draft or release: under `full` the orch releases its bundles itself, bounded to darn light or solid from listed bug notes (D7).
- Event record place: Bolt, under its `_lym`, with a by-line-id replayer, since the prime's `.lym/` is machine-local and a hub may span machines (D8).
  `commitDirty` stages Bolt's whole tree under the board's write lock, so the event file rides the board pusher with no new push path.
- Writers: the existing choke points, the board write section, `configengine.Set` and `Unset`, the loom and tender settling verbs, the dobby, and the Slack creel post (D9).
  A run's row-by-row status writes are left out to keep the record readable.
- Pruning: in the writer, a day of slack past the bound, rather than in `lym cleanup`, so the record stays bounded even when no one runs cleanup.

### Turn 3 — lens review

Six forks returned reports: interactions, existing-paths, bound-breaker, walkthrough, board-scope and leanness. Duplicates are merged below.

- Board write section appending under the lock it already holds deadlocks (existing-paths 1, walkthrough 1, bound-breaker 1, interactions 2): fixed in D8, a caller holding the lock appends under it.
- Held notes come due and are listed, turning the backlog into tasks (interactions 1, walkthrough 2, bound-breaker 2): fixed in D6 with a held set apart from the seen set, never listed and never due.
- Trust fixed at listing while comments arrive later (bound-breaker 3): fixed in D1 and D5, trust read fresh at each write, an intake-strand note must name a listed issue, and a failed trust read refuses the write.
- An intake strand outliving its record writes unguarded (interactions 3): fixed in D5, every write from an unnamed intake strand is refused.
- The orch acting on a line after a note was marked (interactions 4): fixed in D7, the orch reads each note before acting and skips a marked one.
- Two notices for one intake (interactions 5, walkthrough 6): fixed in D2, the agent sends no message.
- Two events per intake import (interactions 6, bound-breaker 6): fixed in D9, the board write section's event carries the import's outcome.
- Which level the orch settles a triage line under, and beam-only `full` (interactions 7, walkthrough 5): fixed in D6, triage runs only with the prime at `full`, and the line carries `autonomy: full`.
- Replayer needed on every Bolt commit and version skew (existing-paths 2, bound-breaker 4): fixed in Constraints, registered wherever the board's is; an older build takes today's unclaimed-path fallback.
- `outsider_text` lost on board replay or cleared by upsert (existing-paths 3): fixed in D5, sticky in the replayer's field table and not settable by upsert.
- A board change lost on replay still shows as done (existing-paths 4): fixed in D9, the board's replay writes an event naming the loss.
- The `lym config` editor bypasses `configengine.Set` (existing-paths 5): fixed in D9, the editor's save writes one event per changed key.
- Program-made config writes mislabelled (existing-paths 6): fixed in D9, the program is the actor.
- Seen set lost on an owner-machine move (existing-paths 7): fixed in D6, the new owner holds every bug note it finds, so none turns into a task unseen.
- Halts evented on every probe tick (bound-breaker 5): fixed in D9, once per halt.
- Local appends out of time order (bound-breaker 7): fixed in D8, time stamped under the lock.
- Two intake agents across an owner move (bound-breaker 8): rejected, the move is rare and the intake verbs settle each issue once.
- Collaborators editing a trusted issue (bound-breaker 9): fixed in D1 as a stated bound.
- Slack posts carry no entry (walkthrough 3): fixed in D9, the entry is read from the `[operator] <kind> <slug>` opening.
- A note with two module labels in two groups (walkthrough 4): fixed in D7, each note joins one group.
- Triage tasks outside `fix-wave` (board-scope 1): fixed in D7, the task stays in its note's project or the one the hub's board rules name.
- Orch releasing tasks itself is the parent's call (board-scope 2): rejected, the entry's Open section asks Discussion to choose, so it is the writer's pick, recorded in Q1.
- Darn `solid` for bundles (board-scope 3): rejected, the operator asked for bundles and the board policy runs a bundle as `solid`; the reason is added to D7's rationale.
- Board-policy edit beside the heddle note F6 (board-scope 4): rejected, F6 is a note and no conflict stands today.
- PATTERN restatements and repeated facts in Constraints (leanness 1, 2): fixed, cut.
- Auto-mode assumptions restating picks (leanness 3): fixed, a pointer to the ledger.
- Open risks entry repeating D7's bound (leanness 4): fixed, dropped and folded into D7's bound.
- Code-read list in Notes for the plan writer (leanness 5): fixed, moved to `relevant.md`.
- D7 repeating D6's level rule (leanness 6): fixed, cut.
- D9 rationale repeating the row-status exclusion (leanness 7): fixed, cut.
- A note left by triage named in the record with no verb to write it (leanness 8): fixed, the claim is cut.

## Rejected alternatives

- Automatic intake of every open issue with a per-note provenance rebuilt from issue numbers (the earlier D13 and D15): three Discussion rounds kept finding paths around it; filtering at intake by author removes the path.
- A cold triage agent: the operator ruled the orch triages, since it sees the board and the runs.
- Bundles filed as drafts for the operator to release: stalls every overnight fix until the operator returns, which defeats `full`.
- The event record in the prime's `.lym/`: machine-local, so another machine of the hub never sees it.
- One tracked file per machine in Bolt: avoids replay but breaks the operator's "one file per hub".
- A git `merge=union` attribute on a Bolt file: Bolt's diverged pushes go through fabric's replayers, not git merges, and union keeps pruned lines.
- Pruning in `lym cleanup`'s logs segment: cleanup may not run for days; the writer prunes on append instead.
- A Slack line per triage: under `full` only severe halts reach Slack; the digest is the operator's read on return.
- Recording every run status write: floods the record with row steps the digest reads from the board.
- A config key for the bundle size: two notes sharing a module label is the board policy's rule, and nobody asked to tune it.
- Triage limited to darn `light`, as the earlier task's D14 had it: the operator now asks for bundles over many small tasks, and a bundle runs `solid` by the board policy.
- Trust carried from the dobby's listing into the agent's writes: a comment arriving after the listing would land unmarked.
- The outsider mark judged per issue a note names: the agent's context holds every issue the strand read, so a note naming a trusted issue can carry an outsider's text.

## Review rounds

- Round 1 (16 findings, all fixed): the outsider mark is judged per strand from the reads the intake record keeps, and every GitHub read runs before the board lock (D5);
  the intake record holds the strand's name and a refused fold becomes a new note (D2, D5); a label-only upsert adds module labels only (D5);
  the held set also takes the backlog built while `full` was off, keyed on a triage stamp (D6);
  the orch acts only on `<shortname>:DOBBY`'s triage line and re-reads the kept entry before it promotes, and class 2's wording names the exception (D7);
  appends outside the write section take the lock with a bounded wait and commit their line in the same hold (D8);
  config events are written by `configcli` and each rewriting program, never `configengine`, replay losses are appended by the board caller after the pull, and the run's own status writes are named (D9);
  the D2 refusal test joins the D9 tier1 test, whose config event carries no entry.
- Round 2 (4 findings, all fixed): an intake strand's read records its verdicts before it prints issue text or writes, and fails closed (D5);
  the dobby records the prime's level each tick and holds unseen bug notes filed while the prime was below `full` or no dobby ran (D6);
  every event append commits its own line in its lock hold through a new Bolt verb that takes no lock (D8);
  replay losses are appended after the board pusher's push, `pushOwnerCommit` and the dobby's Bolt pull too (D9).
- Round 3 (2 findings, all fixed): the full-left time is the last tick read at `full`,
  and the gap rule runs on every recording tick against a bound measured from the last tick's end,
  so a dobby restarted below `full` holds the outage's notes (D6);
  a push reports the losses of every replay its retries ran, failed or not,
  and the catch-up's Bolt pull and `boardengine`'s pulled writes append their losses too (D9).

## Question ledger

- Q1 (resolved, auto-pick): Does triage under `full` file drafts or release tasks itself? Releases itself, bounded as D7 states; drafts would wait for the operator all night.
- Q2 (resolved, auto-pick): How does provenance survive from an issue to a note? Automatic intake takes only issues written wholly by the token's login (D1); an import of any other issue marks the note `outsider_text` (D5).
- Q3 (resolved, auto-pick): What does triage never start on its own? Motif tasks, projects, raddle splits, features, profile `wide`, and any note not listed as a bug note (D7).
- Q4 (resolved, auto-pick): Bundling thresholds and intake interval? Two or more notes sharing a module label, or a note waited 24 hours (`beam.triage_wait_h`); intake every 60 minutes (`beam.intake_interval_min`, at least 5).
- Q5 (resolved, auto-pick): Where does the event record live? One JSON-lines file under Bolt's `_lym`, replayed by line id (D8).
- Q6 (resolved, auto-pick): Retention default? 14 days, `report.event_retention_days`, hub-wide.
- Q7 (resolved, auto-pick): Are bug notes on the board when triage first runs triaged? No: they go into a held set that is never listed or due, and stay the operator's (D6).
  The first run is keyed on a triage stamp, and notes that become bug notes because their chain reached `full`, rather than by being filed, are held too, as is every bug note filed while the prime was below `full` or no dobby ran.
- Q10 (resolved, auto-pick): How long does an event append outside the board's write section wait for the lock? At most 5 seconds; a longer wait would stall the verb that made the event, which a missed line never does (D8).
- Q8 (resolved, auto-pick): Should `why` be required? Optional in code, asked of the orch by role text (D9).
- Q9 (resolved, auto-pick): Digest default span? 12 hours, covering a night away.
- Q11 (resolved, auto-pick): How long a gap between ticks reads as an absence (D6)?
  Twice the longer of the loop's idle ceiling and the probe interval, measured from the last tick's end;
  the loop never waits longer than that between ticks unless the dobby was down or the machine slept.
