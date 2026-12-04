---
dispositions:
  - id: F3
    disposition: fixed-differently
    reason: "The premise holds, and the reconnect doc is changed as proposed. The proposed field comments are not used: \"server is the farm server the rig last started\" is false after refuseASecondFarmAndDrain (internal/gatecli/farmrun_integration_linux_test.go:497-501), which starts servers through the rig without storing them in server, and its pair call at :398 pairs a port that port does not hold."
---

# Fixer report, code round 1

## Changes

Commit `ee916bb13`, comments only, in `internal/gatecli/farmrun_integration_linux_test.go`.

- F3, fixed differently:
  - The `server` field comment is now "server is the farm server last started on the listener of port.",
    in place of the proposed "server is the farm server the rig last started.".
  - The `port` field comment is now "port is the port of the paired listener that server dials.",
    in place of the proposed "port is the listener port the rig paired on.".
  - The `reconnect` doc now reads "on the listener the rig paired", as proposed.

Checks run: `go vet -tags integration ./internal/gatecli`, `lym loom fmt` on the file (nothing changed) and `lym loom lint-comments` all passed.
No test run: the change touches comments only.
No test was added or changed, so no red-check applies.

## Self-check

No fork returned a finding.

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
