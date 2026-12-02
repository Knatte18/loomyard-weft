No findings for fix-code-correctness.

I traced these paths and each held:
- `Stop`, record already terminal: the fold runs before `run.state = rs`, the closure returns `errLeaveRunRecord`, and `updateRunState` maps that to nil. The handle's copy keeps the wait for `finalize`'s save, the file stays as it was, and the held list is then cleared. `observePause` (`wait.go:522-525`) skips a held wait the copy already holds ended, so the clear causes no double count and no loss.
- `Stop`, write fails: `run.state` and `stopMarked` are restored, and the held list stays because the `= nil` sits after the error return.
- `Stop`, non-terminal write succeeds: the fold puts the wait in the written record, so the clear is safe.
- `updateRelaunchRecord`, terminal branch: it folds into `run.state` and returns `errLeaveRunRecord`. The held list stays, and `stopped` is true.
- Fold idempotence: `endOrAppendUsageLimitWait` ends the wait by offset or appends it, so folding twice cannot duplicate it.
- F1 test: the extra write fails while the held list is non-empty. The red-check showed `usagelimitwait_test.go:669` failing under the clear-on-every-return mutation.
- Unchanged callers: no signature changed. `stopForRelaunch` and `beginUsageLimitWait` are unaffected, and the `unrecordedUsageWaits` greps show no other reader or writer.

Tool calls:
1. grep of `endOrAppendUsageLimitWait`, `updateRunState` and every `unrecordedUsageWaits` use: the fold's idempotence, how `errLeaveRunRecord` is mapped, and the other readers of the list were not in context.
2. Read of `wait.go:505-540`: whether clearing the held list in `Stop` could double count or lose the wait in `observePause`; `wait.go` was not in context.

Throwaway repositories created: none.
