```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the F1 and F2 fixes.

**Findings left unchecked:** none. Both F1 and F2 were searched.

**Findings**

1. **MEDIUM**: `_lym/landing/summary.md`, Tests, tier0 bullet and Recordings bullet (F1); `internal/farmserve/provision_test.go#TestAptReaders`.
   - **Summary:** The new `simulate-missing` recording is not in the readers' table, although the change description says the held-lock and cause readers run over every recorded `apt-get` answer.
   - **Evidence:** `summary.md` says "the held-lock and cause readers over every recorded `apt-get` answer", and the F1 fix names `simulate-missing` in the Recordings bullet of the same section.
   - `provision_test.go:124-130` lists only `update`, `held-update`, `held-install` and `install`.
   - A `{"simulate-missing", false, "E: Unable to locate package lym-no-such-package"}` row would make the claim true.
   - `testdata/apt-get/SOURCES.md:3-4` also says the answers are ones "that its readers run over", which the row would satisfy for this recording.

**F2:** no findings.
- All `finishProvision` calls go through the new drain loop.
- `requestLease` is the only other path to `queueLease`.
- `doc.go:81`, `scheduler.go:35`, `gateslot/doc.go:66` and the summary's "Leases that arrive earlier wait" still agree with the code.

No other mention of the old name `TestAptGetUpdateContract` turned up in the searched trees (`internal`, `cmd`, `docs`, `pattern`, `_lym/landing`).

No throwaway repositories created.

**Tool calls**
1. `grep` for simulate, contract and apt mentions: my context's earlier search predated the edits and covered the test rename only in part.
2. `grep` for `provisioned`, `waiting`, `queueLease` and arrival-order wording across farm packages and docs: my context had searched `internal/farmserve` code only, before the fix.
3. `grep` of `provision_test.go#TestAptReaders` and recording names in tests: my context had never read that test.
