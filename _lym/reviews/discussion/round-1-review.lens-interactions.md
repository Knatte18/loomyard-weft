```yaml
lens: interactions
outcome: reported
```

Task: interactions lens, checking every pair of decisions in the record that act on the same state, plus each acceptance criterion and constraint against the decisions it touches.

**Pairs checked**
- D1 × D2 (`orch-wake` setting cell vs `beam.orch_wake_batched`): held.
- D1 × D3 (arbiter settle as a batched `lym-settle` event): held.
- D1 × D4 (grant as `lym-settle`; the raised cap's halt stays severe, not batched): held.
- D1 × D5 (re-run as `lym-settle`; the second halt is a `hand-back` that wakes the orch): held.
- D1 × D9 (triage outcomes as `lym-settle` vs the flush's run-slug filter): **broken** (F1).
- D1 × Constraint PATTERN-hub-events (a failed write never fails its caller vs a batched landing clearing its owed line at once): **broken** (F2).
- D1 × D8 (digest reads the `class` field; the flush records its line count): held.
- D3 × D4 (hard cap with an open BLOCKING decision-class finding): **broken** (F3).
- D3 × D2/`accept-held` (accept at the hard cap is held over BLOCKING, so D3 hands on): held.
- D3 × D9 (the triage agent skips `Decision for` notes): held.
- D4 × D5 (separate records in the run's records; restart reads each): held.
- D4 × driver rule order (the awaits-operator fact reads the grant ahead of the arbiter): held, as far as the grant goes.
- D5 × D1 landing class (landing notice after a re-run is batched): held.
- D5 × `ClassLanding` third-halt bound: held.
- D2 × D9 (`triage-agent` row per note level; `darn-from-triage` stays `orch` for the fallback): held.
- D7 × D9 (the orch takes calls unasked; triage leaves the orch at `full`): held.
- Acceptance D1 vs D9: no criterion checks that triage `lym-settle` events reach the flush; this is the gap behind F1.
- Acceptance D4/D5 vs D3: no criterion covers a decision-class BLOCKING finding at the cap; this is the gap behind F3.
- Constraints PATTERN-autonomy-table, sole-parsers, stencil-ownership, reed-panes and dobby-runs against D2, D5 and D9: held.

**Findings**

F1. MEDIUM, design, `_lym/discussion/decision-record.md:61` (D1 flush scope) with `:206` (D9 "Each outcome is a `lym-settle` event"). The flush takes only "events of runs whose parent beam is the dobby's worktree's beam, looked up on the board by the event's slug". A triage outcome concerns a note, not a run, and the dobby's triage events carry an empty slug today (`internal/dobbyengine/triage.go:331`, `recordEvent(hubevents.KindTriage, "", …)`; intake does the same at `internal/dobbyengine/intake.go:148`). A slug-less or note-slug event fails that lookup. D9's outcomes are batched by default, since `lym-settle` is in the default list, so the flush drops them and the orch never sees them. That contradicts D1's Bound ("holds nothing back") and D9's Open risk ("seen only in the report"). Fix: D1 states how a slug-less or note event is scoped, for example by the dobby's own worktree for its own triage agent, and D1's acceptance test adds a triage outcome.

F2. MEDIUM, design, `_lym/discussion/decision-record.md:56` ("A batched landing clears `landnotice`'s owed line at once") against the Constraint at `:223` and the hub-events contract in `internal/hubevents/doc.go` ("A failed append is logged and never fails the verb"; an append also fails when the lock wait runs out, `internal/hubevents/record.go` `appendLocking`). Today a landing notice goes by creel whether or not its hub event is written. Under D1, a landing whose event append fails is cleared as owed and never reaches the flush, so the orch loses it with no trace. D1's Bound "holds nothing back from the event record" is true only of events that were written. Fix: clear the owed line only once the event append succeeds, and otherwise post the notice at once.

F3. MEDIUM, design, `_lym/discussion/decision-record.md:123-129` (D4) with `:93-107` (D3). When a segment reaches its hard cap and the open BLOCKING finding is decision-class, D4 has the driver record the grant and "continue the round" itself. No arbiter runs and no `--in-scope` ruling is made, and `--in-scope` is the only way a decision finding reaches the fixer (`internal/shedadapters/circling.go:40-43`, `internal/shedadapters/bouncer.go:1915`). The extra round's fixer leaves the finding alone, the next review finds it again, and at the raised cap it becomes the `operator-step` severe halt. Meanwhile D3, which could have ruled it in scope once the grant puts the round below the effective cap, never runs, so D4's round is spent for nothing on the case D3 exists to settle. Fix: D4 sends a granted round whose open BLOCKING finding is decision-class to the arbiter (D3's below-cap path) instead of a bare continue, and the D4/D5 acceptance test adds that row.

Tool calls:
1. grep for `EscalationHardCap`/`EscalationDecision` in shedadapters, sheddriver and shedarbiter: to learn which escalation cause a hard-cap round gets, which the manifest did not cover.
2. Read of `internal/shedadapters/bouncer.go` spans 1370-1385, 1550-1562 and 1905-1955, and `bouncerdecision.go` 230-245: to see how a continue at the hard cap is retired and how a decision cause behaves at and below the cap.

No throwaway repositories were created.
