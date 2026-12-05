---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1 (commit `74687f42c`, `reedcli: fix F1`): in `internal/reedcli/cli.go` the reed group's `Use` and the pre-run skip comparison `cmd.Name() == ...` now take `areacli.HostAttachCommand` in place of the literal `"reed"`.
  The `"reed"` arguments to `reedengine.LoadConfig` and `configengine.KeyName` stay: they name the config module.
- Checked with `go build` and `go vet` on `./internal/reedcli`, `lym gate test ./internal/reedcli` (166 passed, 0 failed) and `lym loom lint-comments`.
- No test was added or changed, so no red-check applies.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal: no findings.
- fix-affected-set: LOW, other `"reed"` literals (`termwindow.go:157`, `vscode/config.go:237`, `remove.go:68`, others) — disputed, premise false: they are argv for other attach forms and other verbs, not the Konsole host form the constants comment names, and the review's fix names `cli.go` only.
- fix-consistency: LOW, `internal/reedcli/remove.go:68` spells `"reed"` for the `remove` verb — disputed, premise false: it is outside the attach host form, and reusing a constant named for the attach host form there would misname it.
- No fork returned without a report.

## Disputed

- fix-affected-set and fix-consistency LOW findings above (fork findings, not review findings).
  Ground: premise false.
  Evidence: `internal/areacli/hostexits.go:24-25` limits the declared-once claim to the host form of the attach verb; the sites named belong to other forms or verbs.

## Deferred

None.

## Rulings

None.
