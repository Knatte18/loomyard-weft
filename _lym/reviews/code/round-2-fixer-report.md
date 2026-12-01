---
dispositions:
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
---

## Changes

- F16 (commit 3ee7ad88b): `lymbin.StartFarm` now grants `CAP_SYS_RESOURCE` beside the other ambient capabilities, with `startFarmIn` folded into it and `StartFarmAsNamespaceRoot` deleted; its doc says the capabilities also let it write its user namespace's sysctls.
  The row `ARunnerWhoseNestedUserNamespaceIsRefusedRunsInTheServers` calls `lymbin.StartFarm` and keeps the `sh` wrapper.
  Red-check: with `startRunner`'s fallback disabled, `TestRunSession/ARunnerWhoseNestedUserNamespaceIsRefusedRunsInTheServers` ran and failed (`Run()` returned no result); restored before the commit.
- F17 (commit 3bcf05b02): dropped `-test-shared-userns`, `Options.SharedUserNamespace`, `launch.sharedUserNamespace` and its wiring, so `nested` in `runSession.startRunner` is `s.launch.nonRoot`; dropped the flag from `farmRig.startServer`.
  `farmRig.shrinkRAMRoot` now builds the shrink program in the test and leaves the farm run waiting on a marker.
  The test, once it sees the run's first marker, runs the program through `nsenter --target <server pid> --user --mount --preserve-credentials --keep-caps`, then writes the second marker.
  `farmRig` keeps the server `startFarm` started in a new `server` field, which supplies the pid.
  The unverified points of the fix hold: the rig exposes the pid through that field, the remount succeeds from the joined namespaces, and the unfiltered tier1 run of `./internal/gatecli`, `./internal/farmserve` and `./cmd/lymfarm` passed.
  Red-check: with `result.LowFreeSpace` forced false, `TestRunFarmFallsBackAndRerunsLocally/low_free_space` and `TestRunFarmAttempt/low_free_space_is_no_verdict` ran and failed; restored before the commit.

- Gate repair: the doc comments of `shrinkRAMRoot` and `StartFarm` were rewrapped to one sentence per line, with no line at a fixed column or over the limit.
  Only comment text changed.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: LOW, `shrinkRAMRoot` runs `go` from `PATH` instead of the rig's configurable Go binary — disputed, premise false: `defaultGoBinary` is the constant `"go"` (`internal/gatecli/cli.go:32`), so the two name the same binary.
- fix-affected-set: no findings.

## Disputed

- Self-check finding, fix-proposal LOW. Ground: premise false. The rig's Go binary is `defaultGoBinary`, which is `"go"` (`internal/gatecli/cli.go:32`), the binary `shrinkRAMRoot` runs.

## Deferred

None.

## Rulings

None.
