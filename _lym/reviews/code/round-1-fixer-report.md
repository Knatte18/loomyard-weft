---
dispositions:
  - id: F1
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

## Changes

- **F1.** `restartAs` in `internal/farmserve/restart_linux.go` builds the bare `serve ... -swapped` argv, with one comment line above it.
  `farmModeArgs`'s doc comment and `pattern/PATTERN-cli-cobra.md` say the server restarts in the bare form.
  `internal/farmwire/pairing.go`'s `FarmCommand` comment no longer says the word is ahead of every farm server mode.
  The unverified fact holds: a search of the `*_test.go` files found no check that the server process's argv opens with `farm`.
- **F3.** `TestFarmModeArgs` in the new `cmd/lym/farm_test.go`, with the rows the finding lists.
  Red-checked in tier 0: with the bare-mode case of `farmModeArgs` broken, `BareServeIsKept` and `BareProbeIsKept` failed.
- **F4.** Replaced the sentence in `_lym/landing/summary.md`.
  `updater.connected` confirms that a swapped server removes `lymfarm.previous` at its first connection.
- **F5.** Added the line to `cmd/lym/main.go`'s package doc, split in two sentences to stay under the line limit.
- **F6.** The four wording edits.
- **F7.** Renamed the test.

Changes from the self-check:

- `TestUpdate/AnUpdatedServerWhoseStartProbesFailPutsThePreviousBackWhichServesTheNextRun` now asserts that the restored server's first argument is `serve`.
  Red-checked in tier 1: with `farm` put back into `restartAs`'s argv, it failed with `want "serve" as its first argument`.
- `cmd/lym/main.go`'s package doc says lym's own farm server restarts in the bare `serve` form.
- `_lym/landing/summary.md` states the bare restart and names the bare-form test.
- The header of `internal/farmlisten/update_test.go` and the `receiver` comment in `release_test.go` carry no stale wording.

`lym loom validate-description` passed after the last edit of the change description.
The `_lym` files are not committed by this round.
The last tier 1 run of `internal/farmserve` and `internal/farmlisten` passed with one test skipped.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, MEDIUM, change description still says the server restarts with `farm`: fixed.
- fix-code-consistency, LOW, stale header in `update_test.go`: fixed.
- fix-code-consistency, LOW, `receiver` comment says old binaries: fixed.
- fix-code-consistency, LOW, change description omits `TestFarmModeArgs`: fixed.
- fix-proposal, MEDIUM, change description still says the server restarts with `farm`: fixed (same as the consistency finding).
- fix-proposal, LOW, stale header in `update_test.go`: fixed (same as the consistency finding).
- fix-proposal, LOW, package doc omits lym's own bare restart: fixed.
- fix-proposal, LOW, no test fails if the restart goes back to the `farm` form: fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
