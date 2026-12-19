```yaml
lens: interactions
outcome: reported
```

Task: interactions lens. I checked each pair of the record's decisions that act on the same state, then each criterion and constraint against the decisions it touches.

**Pairs checked**
- D1 × D3/D5 (rules as rows, mapping proven by a kept flow; the catch-up table becomes rows plus hub cases): held.
- D1 × D9 (the loop's choice of lock wait as a D1 rule; the fresh-start wait becomes a field): held. The rule takes both waits as inputs.
- D2 × D4 (dobbyengine's rig is `tier0` only; the stall chain and relay flows move to `tier0`; the external relay flow keeps `quietCreel`): held.
- D2 × D7 (guard fixtures move into the rigs): held. `TestWire_EverySeamFilled` builds a bare `battenCLI{}` and uses `envkit.NilSeams` with its in-file `intentionallyNil` map, so it needs no receiver fake. Only `TestBattenDriverDeps` uses `newFakeReceiver`.
- D2 × D3 (battencli's `tier0` keeps only pure tables and the D7 guards; the `tier0` rig holds only the receiver fake): held. The many `tier0` users of `newFakeReceiver` go under D3 and D6.
- D2 × D8 (kept fakes gathered in the rigs, unused ones deleted): held.
- D2 criterion × battencli's `testmain_integration_test.go` (it declares the `pairPushCounter` seam type outside the rigs): held only if that counter is not read as a fake. It is in the same package, so it can move. Not raised.
- D4 × D9 (the stall chain and relay flows move into `tier0`, while D9's criterion compares `tier0` sleep to the 3 seconds): held. Their `tier1` cost row shows 0 sleep seconds, so the move adds none.
- D4 × D10 (dobbyengine reports no `tier1` figure; battenshed keeps a `tier1` row with 0 git calls): held.
- D5 × D10 (D5's criterion says hub copies fall, measured by D10 as copy-helper calls counted over the source): broken, F1.
- D6 × D9 (D6's deletion clauses and its matching criterion, against D9's deletion of every lock subtest that sleeps): broken, F2.
- D9 × Constraint "production behaviour does not change" (the new fresh-start wait field): broken, F3.
- D6 × D7 (the other tests in the guard files are judged by D6): held.
- D3 × D4 for battenshed (a seed-child producer table in `tier0` beside the kept `tier1` child-process test): held. D4 states what only the `tier1` test reaches.
- D1 × Constraint on the ratchet files (`innerrun.go`, `wire.go`, `arm.go`) and × `PATTERN-test-only-code`: held. D1 does not say where the new functions go, so a new file stays open to the plan.
- D5 × D3 (the wrong-worktree refusal asserted in one flow): held.

**Findings**

- **F1 — MEDIUM — design — `decision-record.md` D10, third bullet, and the D5 acceptance criterion.**
  - Summary: the hub-copy figure counts copy-helper call sites in the source, so it cannot see D5's per-row cuts.
    The catch-up empty-object table copies a hub per row from one call site inside its row loop.
    D5 turns it into one hub case per kind mapping, which keeps that count the same or raises it while the copies made at run time fall.
    So the D5 criterion "the count of hub copies … falls" can miss the change it is meant to show, or report the opposite.
  - Evidence: `internal/battencli/catchupflow_integration_test.go:442-447`, where `for _, tt := range tests { t.Run(...) { h := copyRegistered(t, &threePairHub)`.
  - Fix: count copies per run, for example by having the rig's copy helpers count their calls in a `tier1` run.
    Or state the figure as call sites and drop the catch-up bullet from what it is said to show.
- **F2 — MEDIUM — design — `decision-record.md` D9, third paragraph, against the Goal and D6.**
  - Summary: D9 deletes every `TestRun_LockOwnerAndWakeups` subtest that sleeps or holds a real lock, whatever else covers it.
    Its loop flow keeps only the fresh-start refusal and the re-exec refusal.
    That leaves these rules with no row or flow:
    - a re-exec whose record another dobby rewrites during the wait posts nothing;
    - a re-exec takes a lock released inside its wait and owes no full pass;
    - a record with this pid and no ticks reads as a re-exec, owes a full pass and gains the ticks.
  - This contradicts the Goal's "No rule is left untested" and the D6/D7 criterion that matches each deleted test to its cover.
    D9's deletions match no D6 clause.
  - Evidence: `internal/dobbyengine/loop_test.go:439-460`, `:462-479` and `:517-532`; D9 in `decision-record.md`.
  - Fix: have the loop flow also drive the wait-then-acquire step and the record-rewrite step with short injected waits.
    Or move these rules into D1 rows, and make D9's deletions subject to D6's matching.
- **F3 — MEDIUM — design — `decision-record.md` D9, first paragraph, against the Constraints' "Production behaviour does not change".**
  - Summary: D9 says production passes the probe grace into the new fresh-start field, but no production code sets any dobby lock wait today.
    The re-exec field's zero means ten seconds, and the fresh start waits the `lock.ProbeGrace` literal in `run`.
    D9 does not say what a zero fresh-start field means.
    If zero means no wait, a `Deps` builder that leaves the field unset changes the fresh start from a 250 ms wait to an immediate refusal.
  - Evidence: `internal/dobbyengine/loop.go:111-112` and `:392-397`.
    A grep finds no production setter of `dobbyengine` `ReexecLockWait`: the only setter is `internal/slackcli/wiring.go:399`, for the Slack relay.
  - Fix: state that a zero fresh-start wait means `lock.ProbeGrace`, as the re-exec field's zero means its default.
    Or name the one production builder that sets the field.

Tool calls:
1. One Bash call read three things my context lacked.
   - `internal/battencli/wire_seams_test.go:318-345`: what fixture `TestWire_EverySeamFilled` uses.
   - `internal/battencli/catchupflow_integration_test.go:409-468`: where the empty-object table copies its hub.
   - A grep for production setters of `ReexecLockWait`: who fills the loop's lock waits today.

I created no throwaway repository.
