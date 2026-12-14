---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed wording tied the exit code to the check after an install, but the verb also exits non-zero with no terminal, after a no and with nothing to install, so the sentence says the last check."
  - id: F2
    disposition: fixed-differently
    reason: "The proposed unconditional ErrFields puts {\"items\":null} on every refusal before an install, which the terminal summary prints as a bare setup: line, so runSetup keeps output.Err unless result.Installed is true."
---

## Changes

- F1, `docs/overview.md`: the `lym machine setup` entry says it shows the install commands, runs them only at a terminal after y or yes,
  checks every item again after an install, and exits non-zero while an item of its last check is not met.
- F2, `internal/machinesetup/install.go`: when the check after an install fails, `Setup` returns the install's commands and problems with the error.
  Its doc comment says so.
- F2, `internal/machinesetup/report.go`: the `Result.Installed` comment says `Items` is empty when that check failed.
- F2, `internal/machinecli/setup.go`: `runSetup` prints the `setup` object with the error after an install ran.

No test was added or changed, since F2 is no coverage gap, so nothing was red-checked.
The review's unverified fact holds: the fake's `LiveHubs` in `internal/machinesetup/report_test.go` always succeeds,
and no test reaches the failure of the second check.

## Self-check

- fix-code-correctness, LOW, a refusal before any install carries a `setup` object: fixed (merged with fix-proposal's second finding).
- fix-code-correctness, LOW, the `Result.Installed` comment is stale: fixed.
- fix-code-consistency: no findings.
- fix-proposal, LOW, the overview's exit-code clause covers only a run that installed: fixed.
- fix-proposal, LOW, a refusal before any install carries `"setup":{"items":null}`: fixed, merged with the first line.

## Disputed

## Deferred

## Rulings
