```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked each pair of decisions that act on the same state, key, row or ordering.

**Pairs checked**
- D1×D3 (arbiter ruling settle is batched as `lym-settle`): held.
- D1×D4 (cap grant is batched): held.
- D1×D5 (re-run is batched, then the landing event is batched too): held.
- D1×D6 (the tackler's hand-back is class `hand-back` and wakes at once): held.
- D1 batched `hand-back`/`chase` × the dobby's existing chase-to-severe timer: **broken** (F1).
- D1×D9 (the triage fallback line has no class): **broken, low** (F6).
- D1×D8 (digest counts wakes per class from hub events): **broken, low** (F5).
- D1 run_settings × the per-worktree flush: **broken, low** (F8).
- D2 `orch-wake` `setting` cell × `stopclass.Decide` (one answer per row): **broken** (F2).
- D2 rows `none` at off/halts × D1 (no `lym-settle` at those levels): held.
- D3 × `accept-held` `held` at full: held.
- D3×D4 (the extended round past the hard cap × D3's `--in-scope` continue): **broken** (F3).
- D4×D5 (separate rows and segments): held.
- D5 × the third-halt severe count: held.
- D7×D9 (the orch's triage fallback × `darn-from-triage` becoming `lym` at full): **broken** (F4).
- D3 notes × D9 triage batches: **broken** (F7).
- D3 note slug × relaunch and later rounds: **broken, low** (F9).
- AC D1/D2/D4/D5/D8 × their decisions: consistent. AC D9's fallback criterion inherits F4.
- Constraint PATTERN-autonomy-table × D1's "a worktree at `full` holds a flush": holds only if gated through `Decide` on `orch-wake`, which F2 puts in doubt.

**Findings**
1. **MEDIUM — D1:** a batched `hand-back` or `chase` can turn into a severe post the orch never saw.
   - The record says a batched hand-back waits for the flush "while the stall chase still counts from the halt".
   - Under full, `chaseStall` posts a stall as severe one `beam.halt_chase_min` after its chase.
   - With `beam.report_batch_min` 60, and `hand-back` or `chase` listed in `beam.orch_wake_batched`, the stop can go severe before any flush reaches the orch.
   - D1 must bound this: `hand-back` and `chase` cannot be batched, or the flush interval caps below `halt_chase_min`, or the chase clock starts at delivery.
2. **MEDIUM — D2/D1:** a `setting` cell names a key whose value is the verdict, such as `KeyDiscussionInteractive`. `beam.orch_wake_batched` is a list of classes and gives no single verdict.
   - `Decide` answers per row, so either the row needs one class per action (an `orch-wake-<class>` row each) or the record must say how `Decide` maps the list to a verdict for one class.
   - As written, no site can ask `Decide` "does `landing` wake?".
3. **MEDIUM — D3×D4:** D3 says the arbiter runs `continue --in-scope <id>` for a ruling that leaves the fixer work.
   - `--in-scope` is valid only on `continue`, and a round at or past the hard cap is never continued.
   - At a capped round, and at D4's extended round (past the cap), the arbiter can only accept, so D3 has no path there for a ruling that needs fixer work.
   - The record says neither whether D4's grant is a continue past `caps.go`'s rule, nor what the arbiter does at the extended round when such a ruling is needed (hand on, or a note).
4. **MEDIUM — D7/D9:** D9 sets `darn-from-triage` at full to `lym`, and its fallback sends a failed batch to the orch as `[dobby triage]`.
   - D7 has the orch take only what the table gives it, and the table now gives `darn-from-triage` at full to lym.
   - So the fallback orch has no row admitting it to make a darn task from the batch.
   - The fallback needs the row to stay `orch` with lym preferred, or a stated rule that the orch takes a failed batch.
5. **LOW — D1×D8:** D8 counts wakes per class "from hub events". That needs every immediate mail recorded with its `class`.
   - A run notice is today no hub event (`runnotice.go` posts creel mail only), so D1's "every event of the five classes records it" adds a new event per run notice.
   - The record does not say so, and AC D8 does not cover it.
6. **LOW — D1:** the `[dobby triage]` fallback line, and the triage line at off/halts, belong to none of D1's five classes, so its delivery under `orch-wake` is undefined. Say that triage keeps its own cadence keys and is no class here.
7. **MEDIUM — D3×D9:** D3 files `Decision for <slug>:` notes and notes for the orch, such as a hub-wide key edit, as ordinary board notes.
   - At full, D9's triage agent takes fresh notes on the triage cadence and may make a darn task from one or fold it.
   - That turns a parent decision record, or an operator-only hub-wide edit, into a released task.
   - The triage agent's bound must exclude decision notes and notes addressed to the orch or operator, or D3's notes must carry a kind or label triage skips.
8. **LOW — D1:** D1 lets a run set `beam.orch_wake_batched` and `beam.report_batch_min` in its run_settings, but the flush is one per worktree's dobby. The record does not say which interval applies when runs disagree, or how a per-run class list is read at the flush.
9. **LOW — D3:** the note slug is made from the run's slug and the finding id, but finding ids restart each round: fabric-slug round 2's F1 was round 1's F3. A later round's ruling on a new F1 overwrites an earlier round's F1 note. The slug needs the round number or the review segment.

No further tool calls made.
