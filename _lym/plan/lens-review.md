# Lens review

Every lens returned a report; each is saved beside this file as `lens-review.lens-<lens>.md`.
Duplicates across lenses are merged and named on one line.

## Findings

- way-forward 1 + forced-edits (older farm protocol), BLOCKING/LOW: fixed as proposed — card 8's `hub.lease` refuses a lease when the held farm's Hello carries another protocol, naming both versions and the `lym gate farm pair` step, with a `TestRunRelay` row; overview Shared Decision added.
- way-forward 2, MEDIUM: fixed as proposed — card 8's `hub.lease` also ends on the farm's drop with a lost-connection error, with a `TestRunRelay` row.
- way-forward 3 + guard-reach 2, MEDIUM: fixed as proposed — card 7 ends an unpack, `InitEmpty` or runner-start failure with an empty `FrameRunEnd`, and card 11 reads a farm refusal as no verdict, so the tier reruns locally; overview Shared Decision added; card 6 names the missing `go` case.
- way-forward 4, MEDIUM: fixed as proposed — card 12's `ensureFarmListener` leaves any live listener alone, draining or not, and only starts one when none is live.
- way-forward 5, MEDIUM: fixed as proposed — card 9's drain cancels leases not yet granted, and the bound now holds.
- way-forward 6, MEDIUM: fixed as proposed — card 12's rerun carries `retryTier`'s `shortage`, `crash`/`RunnerCrash` and `pressureStop` marks, with a crash-twice row.
- way-forward 7 + guard-reach 5 + row-validity 7 + forced-edits (socket path limit), BLOCKING/MEDIUM/LOW: fixed differently — the proposal to make a failed socket bind exit the listener, or to rewrite every existing `farmlisten` test path, was not taken: exiting would break `TestRun` and `TestServerDialsTheNextCandidateAndFollowsAMovedListener` (`internal/farmlisten/run_test.go:54,70,87`), whose farm connection is what they pin. Card 9 records a socket that cannot be listened on in `State.SocketCause` with its way forward and keeps holding the farm; calls then run locally; `TestSocket` has a too-long-path row; card 12's tier1 tests fail fast on a path over the limit; card 13 shows the cause.
- way-forward 8, LOW: fixed differently — instead of only naming a way forward on a failed start, card 5 keeps the server serving without a RAM root, logging the way forward (start from the shortcut, as root), and card 7's scheduler refuses leases naming the root; this also resolves row-validity 1.
- way-forward 9, LOW: fixed as proposed — card 13 gives each down reason its next step.
- way-forward 10, LOW: fixed differently — the farm side cannot be told over a closed connection, so card 8 records the refused machine in `State.Refused` and card 13 shows it with its way forward.
- row-validity 1 + forced-edits (RAM root breaks existing tests), BLOCKING: fixed differently — instead of listing the existing tests as targets, card 5 gives an empty `RAMRoot` the meaning "mount nothing" and makes a failed mount non-fatal, so `farmserve` `TestRun` (`internal/farmserve/serve_test.go:144`) and the tier1 tests starting `lymfarm serve` unprivileged keep working unchanged.
- row-validity 2 + forced-edits (`ASecondConnectionOfAMachineReplacesTheFirst`), BLOCKING/MEDIUM: fixed as proposed — card 8 rewrites that subtest to the one-farm refusal.
- row-validity 3, BLOCKING: fixed as proposed — card 6's run mode sets its own `HOME`/`TMPDIR` before any `lymtemp` use, `RunRunner` touches no process environment, and the test drives the built `lymfarm run` from `lymbin.BuildFarm`.
- row-validity 4, MEDIUM: fixed as proposed — card 6 states that a runner whose input closed writes no result.
- row-validity 5 + guard-reach 1, MEDIUM: fixed as proposed — card 12 adds an `execution.farmTree` seam, folds the farm-up check into the production `farmLeaser`, and builds the test's config in memory.
- row-validity 6, MEDIUM: fixed as proposed — the fixture test blocks only while its working directory lies under the farm's `-test-root`.
- row-validity 8, LOW: fixed as proposed — card 9's drain reads through `Timing.After`.
- row-validity 9, LOW: fixed as proposed — `farmRunRequest` takes the identity as a parameter (re-signed head), read by `farmTree.Identity` from `gitrepo`, so the tier0 rows spawn nothing.
- row-validity 10, LOW: fixed as proposed — card 1 lists `internal/farmwire_test#connect` under Uses.
- row-validity 11, LOW: fixed differently — folding the status check into card 12's cut test would make card 12 assert keys card 13 adds later (card order); card 13's tier1 test drops the `bind_cause` check `TestFarmListenAuthenticatesTheFarm` already makes and asserts only the new holder, wait and down-reason keys.
- forced-edits (raw-git pin), BLOCKING: fixed as proposed — card 2 lists `cmd/lym#checkedCallPinnedRawSites`, raised to 5 with a `//gitexec:raw` marker on `ExcludePatterns`'s `r.run(` line.
- forced-edits (start lock taken twice), MEDIUM: fixed as proposed — card 12 has `startFarmListener` alone take the lock; `ensureFarmListener` checks liveness without it.
- forced-edits (`TestPrebuildLym` caller), LOW: fixed as proposed — the target and the claim are removed from card 4.
- forced-edits (`cmd/lymfarm` package comment), LOW: fixed as proposed — cards 5 and 6 name the comment's update for the new flags and mode.
- forced-edits (`docs/overview.md`), LOW: fixed as proposed — card 13 lists `docs/overview.md` and the lines to follow.
- guard-reach 3, MEDIUM: fixed as proposed — the unreachable `vstest` and `results` branches and rows are dropped from card 11.
- guard-reach 4 + coverage (remount refused), MEDIUM: fixed as proposed — card 5 adds a hidden `-test-size` beside `-test-root`, and its tier1 test drives a refused remount.
- guard-reach 6, LOW: fixed as proposed — card 12's `runFarm` calls the phase and `observer.Started` hooks.
- coverage (drain causes), MEDIUM: fixed as proposed — card 9 adds `listenerDrainCause` with a tier0 test of each cause.
- coverage (farm not up), MEDIUM: fixed as proposed — card 12 tier0 row.
- coverage (failed tree send), MEDIUM: fixed as proposed — card 11 returns `fallback` with a row, card 12 runs locally with a row, card 9 says how `FarmLease.Run` reports it.
- coverage (caller deadline), MEDIUM: fixed as proposed — card 11 row.
- coverage (farm-side runner kill, low-free-space sampler, tar refusal), MEDIUM: fixed as proposed — card 7 adds the tier1 `runsession_integration_linux_test.go` with those rows.
- coverage (prebuild failure, 128+signal), MEDIUM: fixed as proposed — card 4 rows.
- coverage (wait record host), MEDIUM: fixed as proposed — card 12 tier0 row and card 13 tier1 assertion.
- coverage (expected run time), MEDIUM: fixed differently — sending a D15 estimate would bring in farm-chooser's D15, which the Goal does not take; the overview and card 12 state the field carries 0 until D15's part fills it.
- coverage (socket location), MEDIUM: fixed differently — moving the socket under `gateslot.Dir` would discard `lymdirs.FarmListenerSocketName`, which farm-core-connect declared for this socket in the hub's farm directory; the overview records that reading of D4.
- coverage LOW (local slot host, down reasons, `WallSec`, `StampFlags`, unset `core.excludesFile` and gitlink, undecoded request, cancel while queued, stale socket, listener start failure, shortage and slice pressure, output match, watchdog flag): fixed as proposed — rows added on cards 13, 13, 11, 3, 2, 6, 9, 9, 12, 12, 12 and 11.
