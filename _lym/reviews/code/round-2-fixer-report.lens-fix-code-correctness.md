```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the fix-round code changes (the auth row, the `emptyRunLedger` removal, and the comment-only edits).

No findings.

- **Auth row:** the hook prints `remote: Permission to ...`, and git adds its own `remote: ` prefix. The failed-push record in the red-check output shows `remote: remote: Permission to acme/code.git denied to someone.`, which still matches the `"Permission to"` and `"denied to"` triggers. The code push therefore returns `ErrPushAuthRefused`, which `executor.go` maps to `OutcomeAuthRefused` and then to `PushFailureAuth`.
- **Red check:** with the `executor.go` auth case removed, the row failed with `class other; want class auth`. The gate package run was green with the case restored, and `git diff` of `executor.go` was empty.
- **Records side:** the records push still lands on origin, so the assertion `requireSyncTip(RecordsBare, recordsTip)` holds, as the green run shows.
- **`emptyRunLedger` removal:** the type, its `sync.Once` and the `"sync"` import are gone, and the package compiles. Nothing else in `broadsync_test.go` used them. The 53 tier-1 tests passed after the removal, so no other test relied on the process-wide registration.
- **Comment edits:** `add.go`, `scratchlink.go`, `anchormove.go`, `revert.go` and `remove.go` changed comments only, so no signature or behaviour changed.

I made no further tool calls: my context already held every file I needed.
