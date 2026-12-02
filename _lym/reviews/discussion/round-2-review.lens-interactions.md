```yaml
lens: interactions
outcome: reported
```

Pairs checked:

- D1 × D5 (trust verdict lifetime vs per-strand mark from intake-record verdicts): broken in wording — finding 3.
- D1 × D3 (trust check on the dobby's listing): held.
- D2 × D3 (one intake record; verb refuses a live strand; dobby starts nothing while an agent is in flight): held.
- D2 × D4 (record's fields vs conclusion trigger "deadline has passed"): broken — finding 6.
- D3 × D2/D5 (dobby's listing vs issues the board already records but that stay open on GitHub): broken — finding 2.
- D3 × D4 (failed numbers recorded at conclusion and left out of the listing): held.
- D4 × D5 (record cleared at conclusion; guard refuses a strand the record no longer names): held.
- D4 × D6 (conclusion at every level, triage line only at full): held.
- D5 × D2 (four outcomes; refused fold imported as a new note): held.
- D5 fold × D6 (a fold can't make a note a bug note; `foldIssue` drops type labels on a note target, `internal/boardengine/intake.go:290`): held.
- D5 merge mark × D7 re-read after merge before promote: held.
- D5 intake record × D4 conclusion × D8 append (intake-record lock vs board write lock): no stated lock order — finding 5.
- D6 bug-note definition (per-entry chain) × D6 held-set rule (last tick's bug notes): broken — finding 1.
- D6 held set × intake-filed notes during a 30-minute agent: held.
- D6 × D7 (seen/held/due sets vs orch's grouping and "waits for a later line"): held.
- D7 × D9 (why on every orch write; optional `why` payload key): held.
- D7 × task guard (`checkTaskCreation` admits the orch): held.
- D8 write-section append × D8 commit-in-hold append (event file shared by a dirty write and a scoped commit): held — the scoped commit may carry the write section's line ahead of its board.json, which the record's claim still covers.
- D8 prune × D8 by-id replay × concurrent appends on two machines: held.
- D8 retention × D10 "span older than the record": held.
- D9 replay-loss append × D8 bounded lock and commit-in-hold: held.
- D9 config events × D3 key validation and dobby's reinterpretation writer: held.
- D2/D4 × D9 (intake start and conclusion events): broken — finding 4.
- D11 × D3 (automatic intake "on under full" vs owner machine only): held as display.
- D12 × D7 (`task` glossary line vs who makes tasks): held.
- Acceptance criteria × decisions: D1–D6 tier0, D5 tier0, D8 tier0, D2/D9 tier1 (row status excluded, config event without entry): held; D10, D11: held; no criterion covers finding 1's case (bug note under a `full` beam while the prime is below `full`).
- Constraints × decisions (replayer registration × D8, `report` hub-wide × D8, `PATTERN-github-auth` × D2/D5 close path): held.

Findings:

1. MEDIUM, design (carries F4) — `_lym/discussion/decision-record.md:150-158` (D6). D6 defines a bug note per entry (its chain resolves to `full` through `LookupAutonomy`) but holds only notes that were "no bug note" on the last tick. A note filed under a beam set to `full` while the prime sat at `true` was a bug note on every tick before the switch, so it is never held. When the prime goes `full`, every such note is listed `new`, and each older than `beam.triage_wait_h` is listed `due` on the next probe tick, which D7 turns into a released darn task. So the backlog built while the prime was below `full` becomes tasks at once, against D6's rationale ("the held set keeps a backlog from turning into tasks when `full` is switched on") and focus item 5. Evidence: D6 lines 151, 157-158; `LookupAutonomy` in `internal/dobbyengine/tasksetting.go:114` resolves per chain; D7 line 181. Fix: on a triage tick also hold every unseen bug note created before the last tick on which the prime's resolved level was below `full`, recording that tick's time in the state record.

2. MEDIUM, design — `_lym/discussion/decision-record.md:79-87` (D3). D3 lists open issues and starts the agent whenever a trusted one is open, without leaving out issues a board entry already records. D5's allowlist lets the strand upsert a new note naming a listed issue, which leaves the issue open, and so does an import whose close failed (`internal/boardcli/intake.go:357-359`). On every later interval that issue is open and trusted, so the dobby starts a new agent; the agent's `lym board intake list` skips recorded issues (`internal/boardcli/intake.go:203`), finds nothing, reports `done` with no `failed` line, and the cycle repeats every interval. Neither D3's "agent spawns only when there is trusted work" bound nor its failed set stops it. Fix: in D3, have the dobby's listing leave out issues the board records (`Board.RecordedIssues`), as `lym board intake list` does.

3. LOW, consistency — `_lym/discussion/decision-record.md:42-43` (D1) vs line 128 (D5). D1 says "a trusted verdict comes from a fresh read each time code needs it and is never carried"; D5 judges an intake strand's upserts and relabels from the record's verdicts with no fresh read, carrying earlier reads' trusted verdicts; only the import reads fresh. Fix: narrow D1's sentence to imports and the dobby's listing, and state that strand upserts are judged from the record's verdicts.

4. LOW, design — `_lym/discussion/decision-record.md:64` (D2) and line 250 (D9). D9 has the dobby write an event for "an intake start and conclusion", but `lym board intake start` is in no D9 writer bullet, so a verb-started intake leaves a conclusion event with no start event and the operator's start is never recorded with its actor. Fix: add `lym board intake start` to D9's writers, with the caller as actor.

5. LOW, design — `_lym/discussion/decision-record.md:60` (D2), lines 106-108 and 131 (D5), lines 96-100 with 212 (D4/D8). D5's write section reads the intake record while holding the board write lock; D4's conclusion clears the record and posts; D9 has the dobby append an intake event under the board lock. No order is given for the two locks: a dobby appending while holding the record lock and a write section waiting on the record lock stall each other until the 5-second wait runs out, and the event is dropped. Fix: in D2 or D8, state that no holder of the intake record's lock takes the board lock, and that the dobby appends after releasing it.

6. LOW, consistency — `_lym/discussion/decision-record.md:56` and lines 61-62 (D2) vs line 96 (D4). D2 gives the agent a 30-minute timeout "extended by usage-limit waits", but the intake record holds only the start time and no deadline; D4 concludes "once ... its deadline has passed", so the dobby has no stored deadline carrying the extension. The board-tidy agent's `TidyState` keeps its `Deadline` (`internal/dobbyengine/state.go:135-139`). Fix: add the deadline to D2's intake record, extended as waits occur.

No tool calls were made; the inherited context covered every check. No throwaway repositories created.
