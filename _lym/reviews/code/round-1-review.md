---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmlacking.go#farmLackingWarning
    summary: The warning never checks that the notice names the hub's current farm machine, so after a re-pair with an unanswering machine it keeps naming the old machine and its setup script.
    fix: "Give farmLackingWarning a second parameter, the hub's current farm SSH destination, and return \"\" when notice.SSH differs from it. At the call site in internal/gatecli/run.go (the farmLackingWarning call inside the MayStartListener branch), pass cfg.Farm.SSH, which is in scope there. Update the two calls in internal/gatecli/pair_integration_linux_test.go to pass the hub's configured destination, and add a row to TestFarmLackingWarning in internal/gatecli/farm_test.go whose notice names packages for ssh://lymfarm@farm.lan:2222 while the current destination is another one, wanting \"\"."
---

### [LOW] The lacking-package warning can name a farm machine the hub no longer uses

**Location:** `internal/gatecli/farmlacking.go#farmLackingWarning`, called at `internal/gatecli/run.go:225`, notice written at `internal/gatecli/pair.go:323-328`.

**Issue:** `runFarmPair` writes the notice only when the probe answers (`probeErr == nil`).
Take a hub paired with machine A that lacks `tmux`, so the notice names A, its setup script and `tmux`.
The operator re-pairs the hub with machine B, which does not answer.
The notice is left as it was, and every gate call then warns that A lacks `tmux` and says to run A's setup script.
The hub no longer uses A, and the advised `lym gate farm pair` probes B, so the warning stays until B answers.
`farmLackingWarning` never compares `notice.SSH` with `cfg.Farm.SSH`.

## Rejected

- Unrequested scope from moving `originSlug` and `holdsParentLock` into `runparentlock.go`: not a defect. Adding the warning took `run.go` from 999 to 1002 lines, past the `PATTERN-file-length` cap. The moved bodies are identical and their caller is unchanged.
- An exact-string assertion on the warning line in `TestFarmLackingWarning`: not a finding. The line is a runtime message built from the notice, not static prose, and the rubric's test-economy rule covers only static prose.
- The setup script installs a lacking package for another hub on the same machine, yet this hub keeps warning until it re-pairs: not a defect. The goal says to clear the notice when a pairing finds nothing lacking, and the warning names `lym gate farm pair` as the way forward.
- The two-way door and `farm` blast radius in `_lym/landing/summary.md`: correct. The diff adds a new cache file under `.lym/farm` that older binaries ignore. It changes no record another binary reads and pushes nothing.
