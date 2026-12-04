---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/provision.go:465
    summary: the no-package-tool branch reports the farm ready even when the machine's git or tmux fails lym's floor, skipping the floor refusal the install path gives
    fix: "In machine.provision's `if m.installer.program == \"\"` branch (internal/farmserve/provision.go:465-468), call `m.toolBelowFloor()` before reporting ready and return `nil, down` when it is non-empty; otherwise keep the log line and `return []string{}, \"\"`. toolBelowFloor reads m.toolLines(), which the branch has not invalidated, so no forgetToolLines call is needed there."
---

### [LOW] A non-root farm with no package tool skips lym's git and tmux floor

**Location:** `internal/farmserve/provision.go:465`

**Issue:** `packagesToInstall` (`provision.go:96-101`) adds `git` or `tmux` to the install list when the machine's version line parses and fails lym's floor.
On the install path, `toolBelowFloor` (`provision.go:476`) then refuses the caller, naming the tool and the way forward.
The new branch returns `[]string{}, ""` before that check, so a non-root farm whose git or tmux is below the floor reports `Ready` and logs the tool as a package it "lacks".
Its runs then fail later without that cause.
The reach is small, since the non-root mode is set only by `-test-root` (`cmd/lymfarm/main.go:258`), but the farm's floor refusal is a contract its docs keep in every mode.

## Rejected

- Handler: `farmRig.awaitProvisioned` repeats the poll loop of `eventually` (`internal/gatecli/test_integration_test.go:534`) rather than reusing it. Not kept: it needs a longer bound and an early failure on `Down`, which `eventually`'s fixed 30-second bound and boolean predicate do not give.
- Handler: the summary's claim that the new `TestRun` subtest fails on the base depends on the host's `apt-get` and user id. Not kept: as non-root, the base's `apt-get` either cannot lock the lists or is missing from PATH, and both refuse the Provision. A root test process is outside the scope of the claim.
