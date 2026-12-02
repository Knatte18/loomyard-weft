```yaml
lens: fix-consistency
outcome: reported
```

No findings. I read nothing the context lacked except the one grep below.

Checked for twins and siblings:
- **Other `reader.upstream` callers:** many verbs still use it. These include `pull.go`, `handover.go`, `merge.go`, `parenttips.go` and `anchorchange.go`. The summary's "upstream" read bullet and its note on changed error wording therefore still hold. The fix to `bolt.go` changed only the one site the review named.
- **Other readers of `UpstreamSHA` in `bolt.go`'s neighbourhood:** `pull.go:867` and `destroy.go:2213` already read through `UpstreamSHA`, so `bolt.go` is no longer the odd one.
- **`replay.go` and `warpforward.go`:** the new reader there is local to the call, as the summary's exported-reads bullet describes. The signatures are unchanged, so no caller needs an edit.
- **`broadlocks_test.go`:** the summary names `TestRecordsWriteLock_MergeInRecordsTheStartsLandedWhileItWaited` as the pin for merge's pre-lock and locked reads. That test now also covers the locked dirty check, so the reference still agrees.

Calls made (1 of 6):
1. `grep` for `reader.upstream(` and `.UpstreamSHA()` in `internal/fabricengine/*.go`, non-test. I used it to see whether the F1 change left a twin using the other upstream read. The context held only the files the fixer read.

No throwaway repositories created.
