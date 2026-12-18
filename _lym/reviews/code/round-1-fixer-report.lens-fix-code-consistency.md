```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency lens, rerunning F2's set search (waits on a file still on `eventually`).

**Findings**

1. LOW. `detachRig.waitInvocations` in `internal/gatecli/detachfront_integration_test.go:368` is the twin of `standIn`, which the fixer moved. It waits on `len(r.invocations()) >= count`, which reads the stand-in's record file through `r.observed.tierRecords`. It still polls on `eventually`'s 10 ms sleep.
   - The fix moved `runningGate.standIn` to `eventuallyAt(t, ..., g.record, ...)` but left this wait on the same file.
   - It contradicts `eventually`'s doc and the change description, which say `eventually` stays only for states no file change shows.
   - A file event shows each change here, since a record append is a file write. Move it to `eventuallyAt(r.t, "the stand-in's tier invocations", r.observed.record, ...)`.

2. No finding. The other `eventually` calls in `internal/gatecli` fall in the review's leave-alone classes:
   - Process ends through `processGone` and `farmkit.ProcessesNaming`.
   - The slot-free waits (`detachfront_integration_test.go:390`, `scopes_integration_test.go:278`, `test_integration_test.go:860` and `:2005`), which read slot locks.
   - The in-memory buffers at `farm_integration_linux_test.go:300` and `farmrun_integration_linux_test.go:759`.
   - `farmrun_integration_linux_test.go:661`, the listener's exit.
   - `farmrun_integration_linux_test.go:1120` and `:1220`, the run-directory waits.
   - `heavytree_test.go:69`, the mutex.

   I did not check what the slot-free conditions read beyond the review's classification.

**Findings whose set I left unchecked:** F1, F3, F4 and F5 have no set premise. I did not recheck F4's other doc sites, such as `waitFarmStatus` callers' comments, beyond the changed text.

**Tool calls**
1. `grep` for every `eventually(` call in `internal/gatecli/*_test.go`, to rerun F2's set search. My context lacked the full list of remaining callers.

No throwaway repositories created.
