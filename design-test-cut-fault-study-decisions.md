# Decide on the findings of the test cut fault study

`test-cut-fault-study-decisions` · Note · feature

Depends on: [`test-cut-fault-study`](design-test-cut-fault-study.md)

The report is `docs/research/test-cut-fault-study.md`.
The tests caught 50 of 60 small faults before the shed, webster and loom cuts, and 48 after them.
That difference is too small to be a finding by itself, but one lost fault shows a real gap.

Decisions it asks for:

1. **D2 of `landing-fabric-cut-redo`: keep it, with two additions, before the `cut-*` drafts are released.**
   - Add a fifth risk beside W, G, P and U: a record or a run state is written wrong.
     The one critical fault that was lost is such a break, and none of the four letters names it.
   - Judge a refusal once per verb that must make it, not once per rule.
     Before a test is deleted, name the kept test that drives the same refusal through the same verb.
     When a fake loses a field, do so for every test that set the field.
2. **Close the gap webster's cut left: no test holds that `RecordBatch` refuses during a merge.**
   Give the fake git in `internal/websterengine/gitfake_test.go` its merge-in-progress answer back.
   Add a row to `TestRecordBatch_ParentMovedHead` and one to `TestRecoverBatch_SecondCall`.
   The `recover-batch` half comes from reading, not from a run.
3. **Decide whether to close critical gaps older than the cuts.**
   - `RestorePlan`: no test has a corrupt kept copy (`TestRestorePlan`).
   - The Finalize goto guard: no test has exactly one dirty path (`TestFinalizeDirtGuard`).
     Finalize refuses the same dirt itself.
   - The delete-order check: no test has an unreadable answer (`TestLaterDeleteReferences`).
   - Parent locks of other processes: `Store.Release` compares the owner again, so this one can stay as it is.

`accept-audit`'s `next` field also lost its tests, but webster's cut names that loss itself, so it asks for no decision.
