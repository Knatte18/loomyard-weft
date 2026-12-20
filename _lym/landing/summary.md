# Fold tendercli's hub-backed tests into flows that build each hub once

`internal/tendercli` ranks among the costliest Go test packages by the processes and git calls its tests start.
This folds the tests that each built their own hub into ordered flows that share one hub, and resets the pause record state between steps.
Only test files change.

| `internal/tendercli` tests | Before | After |
| --- | --- | --- |
| Processes | 454 | 412 |
| Git calls | 454 | 412 |
| Top-level tests | 15 | 10 |

The after figures were measured on the host `septim`, where all 50 tests and subtests passed.

The drop is small, about 9 percent.
Copying a hub costs few git calls.
Most of what remains comes from the steps themselves: the pause and resume commits and pushes,
the caller-rules flow's two added pairs, and the hub templates.
No further fold sheds much without cutting those steps.

- `TestPauseResumeAndRevive_WriteLiftRefuseAndTellOverTheHub` now also runs the steps of five former tests on its one hub:
  the pair runner's pause geometry, the already-paused answer with `--hold`, `PausePair`'s single entry,
  the catch-up's entries from pause intents, and `status`'s failed pushes.
  Each step sets the live entries it reads before it runs and clears them when it ends.
  The failed-push step runs last, so its recorded failure reaches no push of an earlier step.
  The pause-intent step runs before the Bolt-hold step, so no hold stands when the catch-up pauses.
- `TestInstallNetworkGate_TellsThePairsSlugAndInstallsNothingOutsideAHub` runs its process-kind rows and its two root-anchored board rows on the test's own hub.
  Each board row ends its probe when it finishes, so the next row's record holds only its own operation.
  Only the row anchored below the root still copies a hub of its own, so the hub template without a pair is no longer built.
- `pauseintents_test.go` is gone.
  Its batten-record helper and fixtures are in `cli_test.go`, beside a shared helper that sets a hub's live pause entries.
- No test in `cli_test.go` runs in parallel any more.
  The pause-geometry check used to run in parallel. It is now a serial step of the pause flow.

## To check by hand

- The catch-up step leaves batten records for four extra runs on the prime, and later steps of the same flow run with them in place.
  The flow passes with them there; confirm that no later assertion now holds only because of those records.

## Merge danger

**Door:** two-way
**Blast radius:** tendercli
