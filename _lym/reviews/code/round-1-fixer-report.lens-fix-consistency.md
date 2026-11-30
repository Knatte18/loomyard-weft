```yaml
lens: fix-consistency
outcome: reported
```

Task: checked the fix's change set for disagreement with its surroundings (read-only; I ran no tests).

1. **BLOCKING.** Changed text: `awaitFarmListener`, `internal/gatecli/pair.go:382`.
   The new `time.NewTicker` breaks the daemon-wakeups guard.
   Evidence: `pattern/PATTERN-daemon-wakeups.md`, "The guard": "A `time.NewTicker` or `time.Tick` call outside the declared list fails it."
   `internal/gatecli/pair.go` is not in `unboundedWaitFiles` in `cmd/lym/daemonwakeups_test.go`.
   The gate runs named only farm packages, `gatecli` and `cmd/lymfarm`, not `cmd/lym`, so the guard never ran.
   The pattern puts a bounded wait under a minute outside the wake-up rule, but the ticker scan covers every production file.
   A `time.After` per iteration avoids the scanned call. Listing the file would also pull `listenerStartPoll`, a 20 ms literal, into the sub-second scan, which needs `//lym:one-shot <reason>`.
   Run `cmd/lym`'s guard tests after the change.

2. **MEDIUM.** Changed behaviour: F4 and F5 in `startFarmListener`. The twin left unchanged is the `# Farm` section of `internal/gatecli/doc.go`, about lines 356–385.
   - It says pair "starts the listener detached, ending first a listener on another address". Pair now also ends a listener serving another token.
   - It does not say that pair now waits for the listener to record itself, and refuses when it cannot bind, exits or stays silent for 30 s.

3. **LOW.** Changed file: `internal/farmlisten/state.go`.
   The header "declares the listener's files and its state record" omits the new `TokenDigest` and the `Held` lock probe.

4. **LOW.** Changed file: `internal/farmwire/pairing.go`.
   The header "declares a farm's stored pairing with one hub and its sole parser" omits the new `WSLAsRoot` command line.

Outside the findings: `_lym/plan/16-gate-farm-pair.md` still says the listener is reaped with `proc.Reap`. It is a run record, so I did not count it.

Tool calls (3 of 6):
- Read `cmd/lym/daemonwakeups_test.go` and listed `pattern/`: neither was in context, and the new ticker needed checking.
- Grepped for sibling statements of the changed behaviour in code, docs and `_lym/plan`: those files were not in context.
- Read `PATTERN-daemon-wakeups.md`, grepped `gatecli/doc.go` and the guard's ticker scan: none was in context.
