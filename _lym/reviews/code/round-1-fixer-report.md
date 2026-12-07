---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

- **F1:** added `internal/testkit/ptykit`, whose `Open` returns the master and the terminal end and closes both at cleanup.
  `internal/claudecli/terminal_linux_test.go` is deleted.
  `startInPTY` calls `ptykit.Open`, keeps its sizing, process start and early close of the terminal end,
  and drops its own closes of the master.
  The unverified cleanup order holds: `startInPTY` registers its kill-and-wait after `Open` registers the closes,
  so the process is reaped before the master closes.
  `docs/overview.md` lists the kit.
- **F2:** `internal/claudecli/terminal_other_test.go` is deleted.
  The terminal step of `TestOperatorVerbs_RegisterLoginAndRunOnAnAccount` runs only when `runtime.GOOS == "linux"`,
  and `ptykit` has a non-Linux `Open` that calls `t.Fatal`.

Red check: with `clihelp.TerminalWriter` removed from `runOperatorSession`,
`TestOperatorVerbs_RegisterLoginAndRunOnAnAccount` (tier 1) ran and failed with
`stdin terminal, stdout no terminal`.
The line is restored and the tree matched the commit afterwards.

Verification:

- Tier 2 over `internal/claudecli`, `internal/testkit`, `internal/testkit/ptykit` and `internal/reedengine`:
  1368 passed, 0 failed, 1 skipped (`TestAddStrand_ThePaneRunsInAScopeHeldToTheTemplatesMemoryCap`).
- Tier 1 after the self-check change: 27 passed.
- `go vet` of `internal/testkit/ptykit` passes for darwin and windows.
  `internal/claudecli` was not compiled for those platforms:
  the darwin vet that included it stopped on undefined symbols in `internal/proc`, which this change does not touch.

## Self-check

All lenses returned a report, and none raised a finding.

- fix-proposal, LOW (a note outside its lens): fixed. The package doc of `ptykit` sat only in the Linux file;
  it now sits in `doc.go`.

## Disputed

## Deferred

## Rulings
