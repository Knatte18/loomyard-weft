---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposed case named a live g1 and an empty after list and left the runner open as unverified; the first tick panicked on the nil runner (shuttleengine Runner.SessionState), so the case builds a shuttleengine.Runner over temporary directories with the shuttlefake engine set. It is a separate test function, TestWatch_RecordsTheThresholdsOfTheConfigItLoads, because TestWatch's table has no config or live-strand columns."
---

F2 is a `decision`-class finding held by the parent; this report leaves it out.

## Changes

- F1, `internal/orchcli/status.go`: the `status` help now ends the watcher-thresholds sentence with "null while none is live or it has not polled yet", naming no cause.
- F3, `internal/battencli/overvieworch.go`, `internal/battencli/overview_test.go`: `overviewLabeledOrchLine` draws the thresholds recorded in the state while `WatcherExit` is empty and `WatcherThresholdTokens` is above 0, else the told thresholds.
  The doc comment states the rule and the killed-watcher case.
  `TestOverviewLabeledOrchLine` has a row for a state recording 120000 and 160000 beside the told thresholds, reading `soft 120k / hard 160k`.
  Red-checked: with the new case disabled the row fails with `overviewLabeledOrchLine("") = ("orch  212k / soft 300k / hard 400k ...")`; restored.
- F4, `internal/orchcli/watch.go`, `internal/orchcli/watch_test.go`: the verb passes `c.sleep` to `watcher.Run`;
  `c.sleep` is set at `cli.go:354` on the wiring path that reaches the verb.
  `TestWatch` cases set a no-op sleep.
  `TestWatch_RecordsTheThresholdsOfTheConfigItLoads` writes an `orch.yaml` with `threshold_tokens: 160000`, saves strand g1, lets g1 be live at the first tick and gone at the second, and asserts the state records 160000, not the 1234 of `newTestCLI`.
  Red-checked: with the `WatchConfig` call removed the test fails with `recorded hard threshold = 0; want 160000`; restored.

Gate: `lym gate test --guards ./internal/orchcli ./internal/battencli` passed tier0, vet, tier0 guards and tier1 guards before the commits.
The later doc-comment edit passed `lym loom lint-comments` and a tier0 and guard run of `./internal/battencli`.

## Self-check

- fix-code-correctness: returned no findings.
- fix-code-consistency, LOW: the overview gates on `WatcherExit == ""` where `status` gates on a lock probe, so a killed watcher's thresholds stay drawn; disputed, every fix worse: F3's fix prescribes the gate, and the other gate would need a lock probe on every overview poll.
- fix-proposal, LOW: F3's doc comment claimed more than its gate; fixed, the comment now names the killed-watcher case and the told thresholds.

## Disputed

None.

## Deferred

None.

## Rulings

None reached this round.
