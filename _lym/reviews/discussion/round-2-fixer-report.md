---
dispositions:
  - id: F10
    disposition: fixed
  - id: F12
    disposition: fixed-differently
    reason: "The proposed text cited the verify-budget notice at internal/loomcli/wiring.go:960 through loomcore.ParentNoticeLine; that line is a webster-side NotifyParent field. The budget notice posts unstamped through orchcli.NotifyParent at internal/loomcli/darnwiring.go:316-317, so D2 cites that site. The rest is as proposed."
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed-differently
    reason: "Whether the bad-reed hub holds installed stencils at fabriclayout.StencilsDir could not be confirmed, so the step seeds them itself with seedStencilCopies. The step also reseeds a tapestry run and sits after the heal step and before the wrong-parent step, since a wrong-parent or arras seed refuses before the pin write (sharedbootstrap.go:140-176). The cited reed Up line is arm.go:733, not 731."
---

# Round 2 fixer-report — discussion

## Changes

- F10 (`decision-record.md` D4, D1; `support-log.md`): D4's `internal/loomcli`, `tier1` bullet names one home per single-case flow.
  `prreview_mail` and `notifystamp` fold into a pair-hub family.
  `TestLoomVerbsOverABadReedPair` stays as its own flow and takes two steps.
  `brokerrun` and `resumerefusal` each stay as their own flow over `providerlessHubRegistration`: the broker rows need an unseeded pair and set `PATH` and `XDG_STATE_HOME`, while the resume step needs a seeded go-driver run.
  `resumerefusal`'s origin-record heal case becomes a `lym loom step` step of the bad-reed flow, right after the step that refuses with the bootstrap kind at reed Up, whose bootstrap passes in that state.
  D1 now points at D4's homes.
- F12 (D2, D5), fixed differently: the notice-stamp verdict keeps `loomcli`'s per-seam assertion and drops only the stamp-format check; D5's lower-package line names the stamp's format. The budget notice's site is `darnwiring.go:316-317`.
- F13 (D2, D4): D2 places the assist copy after the run-error branch, computes the fork audit inside the function with `auditFixRound` for a done fixer under a fan, leaves logging and `Forks`/`Warnings` to the caller, and returns the ordered reads still due. D4's `burlerengine` engine flow drives a run error through the caller's `errors.Is` classification, the `ErrRequirementsUnmet` row included.
- F14 (D6, its criterion, `support-log.md` Turn 4): D6 reads the report with `--slug test-cut-loom-plan` and pins `internal/gatecli/report.go`; the false claim is gone from D6 and the support log.
- F15 (Acceptance criteria): both every-branch clauses are deleted.
- F16 (D4), fixed differently: the `stencilpins` step has its place, reseeds a tapestry run, seeds the stencils, drops the status file and enters through `lym loom step`; D4 names `stencilpins_integration_test.go` as the file that goes and keeps `stencilpins.go` and `stencilpins_test.go`.
- Self-check changes: D2's refusal-kind verdict says the bad-reed flow keeps its step refusals as wiring checks; D5's `burlerengine` clause names the engine flow and the function's rows; the support log's Q4 gets a round-2 line and a Round 2 section.

No test was added or changed: the target is a decision record, so no red-check applies.

## Self-check

- fix-consistency, LOW — question ledger Q4 still said every single-case flow folds: fixed; Q4 has a round-2 line.
- fix-consistency, LOW — D2's refusal-kind verdict still said the pre-bootstrap flow's assertions fold: fixed; it says the flow keeps its step refusals as wiring checks and the mapping stays in the table.
- fix-proposal MEDIUM, fix-way-forward LOW, fix-claims LOW (merged) — the `stencilpins` step had no place in the flow and would write no pins after the wrong-parent step or on an arras seed: fixed; the step sits after the heal step and before the wrong-parent step and reseeds a tapestry run.
- fix-proposal, LOW — D5 still promised the run-error branches as rows of D2's function: fixed; D5 names the engine flow for the classification and the rows for the decision.
- fix-claims, MEDIUM — the verify-budget notice was cited at `wiring.go:960` through `loomcore.ParentNoticeLine`: fixed; D2 cites `darnwiring.go:316-317`.
- fix-claims, LOW — `arm.go:731` for reed Up: fixed; `arm.go:733`.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
