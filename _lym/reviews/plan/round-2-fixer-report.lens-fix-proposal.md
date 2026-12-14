```yaml
lens: fix-proposal
outcome: reported
```

Task: check the F12 and F13 proposals the fixer carried out, under the fix-proposal lens.

**MEDIUM**: the test now waits out a production duration.
- **Changed text:** card 7, `serve`'s "a 30-minute idle bound and a 5-second `LockWait`" and `TestViewServe_HoldsOneServerAndEndsIdle`'s second `lym view serve`.
- **Summary:** the reviewer's fix ("This holds whatever `LockWait` is") stops the hang, but the second serve is a built binary that sits out the whole 5-second production `LockWait` before it is refused.
- **Evidence:** `pattern/PATTERN-test-speed.md:246` says "No test in any tier waits out a production duration." Line 241 requires such a bound to be a field or parameter. Card 7 gives `serve` only `--idle-bound`, and `serveOptions(stateDir, idleBound)` takes no lock wait. The board server's tests shorten `LockWait` (`internal/boardcli/serveopts_test.go:97` sets 10 ms).
- **Proposed change:** give `serve` a hidden `--lock-wait <duration>` flag, passed through `serveOptions`, and have the test start the second serve with a short value. The keep-alive stays.

F12's proposal: no findings. Root's `PersistentPreRunE` (`cmd/lym/main.go:235-284`) shows no background child started directly ahead of `serve`'s reap. I did not read the functions it calls.

Tool calls:
1. One `grep` of `cmd/lym/main.go`'s pre-run and of the board serve code's `LockWait` use. My context held neither the pre-run body nor the board tests' lock-wait override.

No throwaway repositories created.
