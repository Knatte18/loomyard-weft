```yaml
lens: fix-consistency
outcome: reported
```

No findings.

- The only other state write is `FinishCancel`, and it now clears `halt_kind`. The writes in `run.go`, `failedstop.go` and both `goto.go` sites were already covered.
- `timingstops.go:309` is the only non-test reader of the go-rule settle actions. Its condition and the doc comment above it both name the landing re-run now.
- The new `halt_kind` assertions in the extended and new tests match the clears in `goto.go`, `failedstop.go` and `persistMarked`.

Throwaway repositories created: none.

Tool calls:
1. `grep` for `SettleVerifyRetry` across the non-test Go files, to find other readers of the go-rule settle actions; my context lacked a repository-wide search.
2. `grep` for `StateCancelled` and `.State = ` in `shedrun` and `shedengine`, to find other status writes that might keep `halt_kind`; my context lacked a repository-wide search.
