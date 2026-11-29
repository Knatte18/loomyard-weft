```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to a goal point of the amended board entry or to an Added-after-Discussion entry.

**Per change (what it traces to):**
1. `boardengine.ErrClaimPushRefused`, wrapped in `SetOwners` around the claim's `pushOwnerCommit` failure: Goal raise site for the claim push, and Exports (claim refusal kind).
2. `shuttleengine.ErrStrandGone` exported, and its `strandGoneError`/`wait.go` users renamed: Goal raise site `strandGoneError`, and Exports (lost strand kind).
3. `websterengine.ErrFixerFork` and `fixerForkError` on the `verifyfixer.go` and `planfixer.go` spawn failures: the parent's 2026-11-29 added entry, and Exports (fixer fork kind).
4. `shedtransient.Class` maps the three kinds to the new `shedengine` transient classes `board-claim`, `strand-lost` and `fixer-fork`. The import allowlist, doc and test rows change with it: Goal "raised as a named kind", and the 2026-11-29 entry's classification. The allowlist edit is forced by this change.
5. `shedengine.StuckCause` (`gate-attempts`, `session-timeout`), the `stuck_cause` history key, `stuckCause()`, the cause added to `foldsInto`, and the doc section: Goal "named kind or field" and Exports (session timeout and gate-attempts Stuck). The fold change is forced, since folding two causes into one entry would lose one of them.
6. `shedadapters` sets the `multillm.go` chair and writer timeouts to `session-timeout`, and the chair gate, writer gate and `burlerfix.go` gate to `gate-attempts`. Tests and doc comments change with them: Goal raise sites (the session timeout reason in `multillm.go`, and the Stuck from `gateFailedReason`).
7. `sheddriver` bounded rows: `decideDrive` rows, `lymClassOf`, `haltCause`, `withinLymBound`, `driveFacts.StuckCause/LymSettles/BoardSync`, `driveDecision.SyncBoard`, and the `settleStop` board sync before a re-step. Goal Delivers: each row, each bound from the table, no notice within the bound, a settle record, a hand-back with its verdict past the bound, and the tackler keeping every other stop.
8. `Deps.BoardSync` and battencli's `BoardSync` wiring to `boardengine.Sync`: Goal Delivers ("a board claim refusal gets a board sync").
9. `classOf` keeps a bounded class through the re-step or hand-back: forced by change 7, since the settle record must carry the class `CountAtRow` reads.
10. `sheddriver/doc.go`, `pattern/PATTERN-shed-driver.md`, and the `budgetExhausted` doc comment: forced by change 7, which makes their text stale. My directive declares no PATTERN changes, so no declared entry is owed.
11. Test edits: `drive_test.go` seeds a spent budget settle, `driverules_test.go` gains rows, `lymsettle_test.go` is new, `stopidentity_test.go` drops the budget row and adds harness fields, and `budgetexempt_test.go` gains a test. All are forced by changes 5–7 or pin them.
12. Commit 589840655 breaks comment lines, and commit d96d2d5 fixes a test seed: hygiene, forced by the traced changes.

**Per decision (what builds it):**
- Goal, board claim (sync, then re-step): changes 1, 4, 7, 8.
- Goal, launch never ready, session timeout, fixer fork and lost strand (one fresh start): changes 2, 3, 4, 5, 6, 7. A launch never ready reuses the existing `ErrNotStarted` and `agent-start` class.
- Goal, bounce budget (one resume, matched on the prefix): change 7.
- Goal, gate-attempts Stuck (re-step in a fresh session): changes 5, 6, 7.
- Goal, bound from the table, no notice, settle record, hand-back with its verdict, tackler keeps the rest: changes 7 and 9.
- Exports, the five named kinds: changes 1, 2, 3, 5.
- Added entry (parent, 2026-11-27, F37: stop identity and the count of entry-less stops): built at the review base, commit 738b26127, which lies outside the range. The diff counts through it in `withinLymBound` and `CountAtRow`.
- Added entry (arbiter, 2026-11-27): it asks for no change beyond the F37 entry, so the same applies.
- Added entry (parent, 2026-11-29, `ErrFixerFork`): changes 3 and 4. `TestClassAndMark`'s fixer row and `TestGoDriver_BoundedRowsSettleOnceThenHandBack`'s fixer row pin it. The change description states the bound the entry asks it to state.

**Findings:** none. Every change traces to a goal point or an added entry, or is forced by one. Every goal point and added entry has a change that builds it. The other gated producers I checked raise no gate-attempts Stuck that the record names. The landing rows' spent-fixer-attempts halts fall in the table's landing class, not the gate-attempts class.

Tool calls:
1. A grep for gated Stuck returns in `internal` that carry no `StuckCause`, plus files that mention gate attempts. My context held only the `gateFailedReason` callers, not every gated Stuck producer.
2. A grep of `landingshed` `parentalign.go`/`finalize.go`, `shedrecipe/entries_gate.go` and `loomshed/verifybudget.go` for gate-exhaustion halts. I needed to rule out gate-attempts Stucks the diff leaves unmarked.
