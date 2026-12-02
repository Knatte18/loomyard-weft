```yaml
lens: fix-affected-set
outcome: reported
```

Task: the fix-affected-set lens, rerunning each set-premised finding's search over the fix.

No findings.

- **F4 (`forgetRefusedUpdate`):** no reference to it is left in `internal/farmserve`, `internal/farmlisten`, `internal/farmwire`, `cmd/lymfarm` or `docs`. Every refusal recorded into `Refused` goes through the `refusedWayForward` text: the chmod and machine-failure branches of `probe` and the `restorePrevious` cause. The remaining "start the farm again from its shortcut" messages (`update.go:192`, `372`, `382`) are not recorded as refused, so they are not in F4's set.
- **F2 (`enterProvision`, `swapHeld`):** `swapHeld` is gone. The only production caller of `enterProvision` is `provision` (`provision.go:430`), and it passes `ctx`. The other reference is the new test.
- **F3 (`RunnerBinary`):** the readers are `connection.go:383`, `serve.go:230`, `probe.go:96`, `cmd/lymfarm/main.go:184`, `main.go:309` and `restorePrevious` (`update.go:433`). They all want the running or installed path, which is the new binary's path after the swap. `restorePrevious` renames the previous binary onto `RunnerBinary`, which is the installed path in a swapped start. That holds in the previous-binary case too, where the old binary was left in place.
- **F1 (re-exec sites):** `restartAs` has one production caller (`serve.go:184`). The reap sits in `serveHeld` after the lock is held (`serve.go:213`), so it covers both the swap re-exec and the rollback re-exec. Both start a swapped image. The early return at `serve.go:200` (lock not acquired on a swapped start) spawns nothing, so it needs no reap.

Not checked: the other finding sets (F5, F6, F9, F11, F12 test gaps, F7, F10, F14) are single-site or test-only additions, and I did not rerun searches for them.

Throwaway repositories created: none.

Calls made:
1. One combined grep over the farm packages, `cmd/lymfarm` and `docs` for `forgetRefusedUpdate` and the refusal wording, the way-forward strings, `enterProvision`/`swapHeld`, `restartAs`/`syscall.Exec`, `RunnerBinary`, and the readers of `Refused`/`Swapped`. My context held only the edited files, not the other call sites or the docs.
