# Decide on the findings of the test cut fault study

`test-cut-fault-study-decisions` · Note · feature

The report is `docs/research/test-cut-fault-study.md`.
The tests caught 50 of 60 small faults before the shed, webster and loom cuts, and 48 after them.
That difference is too small to be a finding by itself.

Already done: the study's two additions to the keep rule of the landing, fabric and git cuts
(a fifth risk, a record or a run state written wrong, and a refusal judged once per verb that must make it)
stand in the bodies of the open `cut-landing-*` tasks, and the fabric and git cuts have landed.

The study's one gap left by a cut, and its `RestorePlan` gap, were in the Webster packages, which are since removed.
The study did not look at Weaver: `internal/weaverengine` asks for a merge in progress in `reset.go`,
and no such check was found in `record.go` by reading.

Decision still open: **whether to close critical gaps older than the cuts.**

- The Finalize goto guard: no test has exactly one dirty path (`TestFinalizeDirtGuard`).
  Finalize refuses the same dirt itself.
- The delete-order check: no test has an unreadable answer (`TestLaterDeleteReferences`).
- Parent locks of other processes: `Store.Release` compares the owner again, so this one can stay as it is.
