---
dispositions:
  - id: F2
    disposition: fixed-differently
    reason: "The template.yaml, gateslot doc.go and dobbyengine template.yaml texts are as proposed. The proposed host field comment in cli.go (Empty places an upkeep call as farm) was not used: run.go sets the placement from gateHost only in the hub's own worktree with the farm on, so the comment keeps that condition on the upkeep case too."
  - id: F3
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "The proposed docs/gate-farm.md text listed the call's own --host among the cases that keep an upkeep run on the hub, which is wrong for --host farm and incomplete for --host auto. The final text states the placement of an upkeep call with no --host and says a call's own --host replaces it. farmdoc.go:125 is as proposed, and the same qualifier went to its other sibling statements."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

## Changes

- F2 (`d5a39df87`): `internal/gateslot/template.yaml`, `internal/gateslot/doc.go`, `internal/dobbyengine/template.yaml` and the `testRequest.host` comment in `internal/gatecli/cli.go` name the upkeep call's override.
- F3 (`09d64e324`): `contracts/stencils/beam/beam-fragment-board-tidy-upkeep.md` says a missing-program skip line is no failure and calls for no note and no rerun with another `--host`.
  The unverified fact: `TestTidyPrompt` in `internal/dobbyengine/tidy_test.go` pins the upkeep call and the absence of unfilled markers, not the fragment's wording.
- F5 (`bb12aaadc`, `e50839342`): `docs/gate-farm.md`, the Farm section in `internal/gatecli/farmdoc.go` and two comments in `internal/gatecli/farmroute.go` state when an upkeep run stays on the hub and qualify the override with no `--host`.
  The `farm: false` bar message in `farmBar` now says the upkeep key overrides only with no `--host`, and the rows of `TestFarmBar` that pin it follow.
  Red check: with the new expected text and the old message, `lym gate test --tier 0 ./internal/gatecli -- -run '^TestFarmBar$'` failed in the rows "a tier kept off the farm stays local", "... when the setting names the farm" and "... on an upkeep call whose --host is auto".
- F6, F7 (`_lym/landing/summary.md`, not committed by this round): the unsupported sentence about Go tests is gone, and the door reads `one-way`.
  The same file's statements of the upkeep placement now carry the no-`--host` qualifier and the bar and failed-attempt cases.
  `lym loom validate-description` passes.
- Gate: `lym gate test --gate code-burler-fix` passed after the last edit, and `lym loom lint-comments` against the merge base passed.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW, `farmdoc.go` "run here only while no farm is up": fixed.
- fix-consistency, LOW, `_lym/landing/summary.md` "only while no farm is up": fixed.
- fix-consistency, LOW, `farmBar` message omits "with no --host": fixed.
- fix-consistency, LOW, `_lym/landing/summary.md` upkeep statements without the qualifier: fixed.
- fix-affected-set, LOW, `farmdoc.go` and `_lym/landing/summary.md`: duplicates of the fix-consistency findings above, fixed.
- fix-proposal, LOW, `docs/gate-farm.md` misses `--host auto`: fixed.
- fix-proposal, LOW, `**Door:** one-way` contradicts the definition in `contracts/specs/loom-final-summary-spec.md`: disputed, every fix worse.
  Returning to `two-way` reopens F7: `contracts/stencils/loom/loom-rubric-code-review.md:122` makes a `two-way` call a finding when the diff changes what a config setting means, and this diff changes what `gate.tiers.<tier>.farm: false` and `beam.gate_host` mean for an upkeep call.
  The two documents disagree for a revertible change of this kind; that disagreement lies outside this fix.

## Disputed

None among the review's findings.

## Deferred

None.

## Rulings

None.
