# Share hub builds across a few flows in the tendercli tests

`internal/tendercli` ranks among the costliest Go test packages by the processes and git calls its tests start
(`docs/benchmarks/test-package-cost-ranking.md`).
Much of that setup is repeated hub builds, so its hub-backed tests now share them.
Only test files change.

- The status, already-paused, `PausePair`, pause-intent and pair-runner geometry tests are now steps of
  `TestPauseResumeAndRevive_WriteLiftRefuseAndTellOverTheHub`, and `pauseintents_test.go` is deleted.
- `TestInstallNetworkGate_TellsThePairsSlugAndInstallsNothingOutsideAHub` runs its board and process-kind rows on
  one hub, and builds a second only for the hub anchored below its root.

| `internal/tendercli` | Before | After |
| --- | --- | --- |
| Processes | 454 | 412 |
| Git calls | 454 | 412 |
| Top-level tests | 15 | 10 |

The drop in processes and git calls is small, about 9%.

Sharing a hub means state can carry from one step to the next.
A step either sets the live pause entries it reads or builds on the record earlier steps left,
and each process-kind row first installs a decoy that reads the opposite of what the row expects.

## Merge danger

**Door:** two-way
**Blast radius:** tendercli
