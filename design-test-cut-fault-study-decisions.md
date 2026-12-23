# Decide on the findings of the test cut fault study

`test-cut-fault-study-decisions` · Note · feature

The report is `docs/research/test-cut-fault-study.md`.
The tests caught 50 of 60 small faults before the shed, webster and loom cuts, and 48 after them.
That difference is too small to be a finding by itself, but one lost fault shows a real gap.

Already done: the study's two additions to the keep rule of the landing, fabric and git cuts
(a fifth risk, a record or a run state written wrong, and a refusal judged once per verb that must make it)
stand in the bodies of the open `cut-*` tasks, and `cut-fabriccli-tier0` and `cut-teardown-tests` were made under them.

Decisions still open:

1. **Close the gap webster's cut left: no test holds that `RecordBatch` refuses during a merge.**
   Give the fake git in `internal/websterengine/gitfake_test.go` its merge-in-progress answer back.
   Add a row to `TestRecordBatch_ParentMovedHead` and one to `TestRecoverBatch_SecondCall`.
   The `recover-batch` half comes from reading, not from a run.
2. **Decide whether to close critical gaps older than the cuts.**
   - `RestorePlan`: no test has a corrupt kept copy (`TestRestorePlan`).
   - The Finalize goto guard: no test has exactly one dirty path (`TestFinalizeDirtGuard`).
     Finalize refuses the same dirt itself.
   - The delete-order check: no test has an unreadable answer (`TestLaterDeleteReferences`).
   - Parent locks of other processes: `Store.Release` compares the owner again, so this one can stay as it is.

`accept-audit`'s `next` field also lost its tests, but webster's cut names that loss itself, so it asks for no decision.
