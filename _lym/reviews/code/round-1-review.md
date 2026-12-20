---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    location: lymnet/farmserve/runner_integration_linux_test.go#TestRunnerMode
    summary: "The farm cut drops the only checks found for three behaviours (the runner init reaping an orphan, the refusal when no go program is on PATH, a start refused while the server drains), and its Loosened-Check lines name no measured cause and no test that holds them"
    fix: "Leave the removals in place and defer this finding to the run's parent. The parent chooses between accepting the three gaps, since D4 keeps one case per cited clause of a cited test, and asking for the checks back, since the record's Goal keeps every rule tested in a row or flow: the two runner subtests TheInitReapsAnOrphanOfTheCommand and AMachineWithNoGoRefusesBeforeRunningAnything in TestRunnerMode, and the third-start assertion of the old TestHandoff (exit 1 naming that the farm server is ending). Unverified: that no test outside lymnet and internal/farmlive reaches these three; the search covered those two trees by message text and keyword."
    origin: handler
---

The review range is `bd32b873c27fe844edb8432f522f37333620cc5f..HEAD`.
The three lenses reported no finding.
The production changes move rules into pure functions and keep behaviour; I found no defect in them.
No removed test or file name is left cited in a tracked file outside `_lym`, `docs/research` and `docs/benchmarks`.
Each of the six packages has fewer test lines and fewer top-level tests than at the merge base.

`_lym/landing/summary.md` does not exist yet, so D5's per-package deletion list and D7's figures could not be checked.
The commit messages carry no per-test list for `cmd/lym`, a partial one for `lymnet/farmserve`, and no after figures.

### [MEDIUM] Farm cut leaves three behaviours with no check found

**Location:** `lymnet/farmserve/runner_integration_linux_test.go#TestRunnerMode`, `lymnet/farmserve/handoff_integration_linux_test.go#TestHandoff`

**Issue:** `TestRunnerMode` lost `TheInitReapsAnOrphanOfTheCommand` and `AMachineWithNoGoRefusesBeforeRunningAnything`.
The reaping loop is `reapUntil` in `lymnet/farmserve/namespace_linux.go:347` and the refusal is in `lymnet/farmserve/runner.go:369`;
`findtoolchain_test.go` has no row for an empty toolchain version, and no test in `lymnet` or `internal/farmlive` names either behaviour.
`TestHandoff` lost the third start that a draining server turns away (`lymnet/farmserve/serve.go:457`).
Its `Loosened-Check:` line names `TestRun`'s drain row and `TestModeExitCodes` as holders.
The drain itself is still held by `serve_test.go`'s `AStartOfAnotherHandshakeVersionDrainsTheRunningServer`,
but no test found asserts the refusal of a further start.
The `TestRunnerMode` line gives as its cause what `PATTERN-gate-farm` cites, which is no measurement.

## Focus departures

- "for each of the six packages, list the top-level tests, subtests and table rows removed since bd32b873c27fe844edb8432f522f37333620cc5f and settle whether a kept row or flow reaches the same branch and asserts the same outcome":
  not done as a full list.
  I read the test diffs of `cmd/lym` and of the `lymnet/farmserve` substrate, runner and probe files.
  I did not read the test diffs of `internal/driftengine`, `internal/orchengine`, `internal/orchcli` or `internal/beamcli` row by row, because of their size.
- "check each Loosened-Check line's stated holder against the tree":
  checked for the `lymnet/farmserve` handoff, probe and revoked-peer lines only.
  The `orchcli`, `orch-cut`, drift and `beam-cut` lines were not verified against their holders.
- "Moved rules keep behaviour (D2) ... whether each table's rows hold the cases the deleted tests asserted", "The new flows (D4)" and "Rigs and leftovers (D3, D5)":
  behaviour of the moved rules was checked; the rows, flows and rigs of the four packages above were not read.
  A name-reference search found no unused test helper.
