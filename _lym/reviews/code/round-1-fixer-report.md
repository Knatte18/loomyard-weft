---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Added the tier3 exception, but the writer asks its parent for the operator's leave to run the test instead of asking the parent to run it: the parent runs no tests, per the record's Seen section and the Root-Cause trailer of 4715a4b5c."
  - id: F2
    disposition: deferred
    reason: "The two assertions and their constants are deleted and the change description says No test seam, but the parent's No test seam entry is not recorded and was not asked for: this session may message the parent only to flag a ruling."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- `3740fb7c5` (F2, F3): removed `gatedReportedFailureRun` and `gatedReportedFailureAsk` from `internal/darnengine/spec_test.go`, and shortened `gatedNoGateStep` there and in `internal/loomcli/wiring_darn_test.go` to the stable prefix.
  The commit carries `Loosened-Check:` trailers, although the F3 proposal expected none:
  against the branch head, the prefix is a looser presence check than the full sentence was.
- `447a7ac91` (F1, F4, F5): the `tier3` exception in the gated fragment, its header and the Go doc comments; "beyond the run item 1 names"; the subject of `DarnTable`'s sentence.
- `7a10d3927` (self-check): the writer asks for the operator's leave, and item 3's `--tier` fallback needs the same leave before a `tier3` test.
- `_lym/landing/summary.md`: the `tier3` rule, the `## Tests` section and the item naming; `lym loom validate-description` passes.

F1's evidence says `tier3` is not marked `manual` on this hub; `_bolt/_lym/config/gate.yaml` does mark it `manual: true`.
The premise still holds: a call that names a manual tier runs it (`internal/gatecli/green.go:337`).

`lym gate test ./internal/darnengine ./internal/loomcli ./contracts/stencils` passed after the last edit (tier0, 0 failed).

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, MEDIUM, item 3's fallback reaches `tier3` unasked: fixed with own change.
- fix-consistency, LOW, "Step 3's" rule in the change description: fixed.
- fix-proposal, MEDIUM, F2 is complete only once the `No test seam` entry is recorded: fixed in this report, by F2's `deferred` disposition and the section below.
- fix-proposal, LOW, the F1 ask requests a run the parent cannot make: fixed.
- fix-affected-set: no findings; it noted the item 3 fallback that fix-consistency raised.

## Disputed

## Deferred

- F2, the record entry. No test in the diff fails on the merge base now:
  the fix is stencil static prose, which `PATTERN-test-speed` says no test pins, and the prefix also matches the base line.
  The parent needs to record it, for example:
  `lym loom decision add --by parent --title "No test seam" --decision "The darn writer's reported-failure run has no test." --rationale "The fix changes only a stencil's static prose, which PATTERN-test-speed says no test pins."`

## Rulings
