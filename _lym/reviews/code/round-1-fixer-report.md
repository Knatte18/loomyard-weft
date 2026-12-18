---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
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
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

## Changes

Each finding was fixed as proposed.
The gate call was `lym gate test --guards` over the changed packages, green before each commit.
`lym loom lint-comments` and `lym loom validate-description` report ok.

- F1, F2 (`internal/shedadapters/bouncerdecision.go`, `roundcontext.go`, their tests), commit `shedadapters: fix F1, F2`:
  - `escalateUndecided` takes the handed map `parentFindings` returns and skips the switch to cause budget when it is non-empty, so the brief carries the fixer's reason.
  - `handedFindings` now follows each finding's `Carries` chain back through earlier rounds' reviews and fixer-reports (`withCarriedHanded`, `carriedHandedReason`).
    `parentFindings`, `RecordInScopeContinue` and `BuildRoundContext` all reach it, so a carried handed finding stays held and one the parent rules on.
  - The subtest `ADesignFindingTheFixerHandedToTheParentEscalatesWithTheFixersReason` is a table of two rows: outside the soft-cap window, and inside it over an open BLOCKING design entry with `BlockingEscalates` and a spent budget.
  - `TestBuildRoundContext` gained the row `RoutedKeepsAHandedDesignFindingHeldAfterALaterFixerDefersItsCarry`.
  - Red-checked, with the code broken in the working tree:
    - Removing `len(handed) == 0` from `escalateUndecided` failed the `inside_the_soft-cap_window_over_an_open_BLOCKING_entry` row: `escalation cause = "budget"; want "decision"`.
    - Reverting `BuildRoundContext` to the direct `HandedToParent` map failed the `TestBuildRoundContext` carry row: F3 not held.
    - Both breaks were restored and `git diff` was empty.
    - The fixture knobs that open the soft-cap window are `BlockingEscalates = true` and `Bounces = spentBounces`.
- F3 (`internal/loomcli/circling.go`, `doc.go`, `arbiterprompt.go`, the arbiter and run-parent stencils), commit `loomcli: fix F3`:
  the `--in-scope` help, flag usage, the `inScope` comments, the package doc, the arbiter prompt verbs and both stencils now name a decision-class finding or a design finding the round's fixer handed over.
- F4 (`_lym/landing/summary.md`): `**Door:** one-way`, and a design-decision bullet saying a fixer-report holding `to-parent` cannot be read by a binary without this change.
  `lym loom validate-description` reports ok.
  The file sits under `_lym`, so it is not committed by this round.
- F5 (`internal/hubgeom/hubgeom_test.go`), commit `hubgeom: fix F5`:
  `TestBurlerGeometry` gained three subtests, each over a hub of its own: scoper go gives true, scoper none gives false, and no gate config gives false.
  Red-checked: inverting the result of `guardsAccepted` failed the scoper-go and scoper-none rows with `GuardsAccepted ... = false; want true` and `= true; want false`.
  The no-gate-config row stays green under that break; it guards the absent-config path, which a different break covers.
  The break was restored and `git diff` was empty.
- F6 (`internal/burlerengine/roundcheck.go`, `profile.go`, `doc.go`), commit `burlerengine: fix F6`:
  the `PriorFinding.Held` and `RunOpts.DecisionsRouted` docs name handed design findings.
  The hand-over sentences in `doc.go` moved up beside the `DecisionsRouted` paragraph instead of repeating.
- F7 (`contracts/specs/shed-recipe-spec.md`, five shipped recipes), commit `recipes: fix F7`:
  the `escalate_decisions` and `decisions_escalated` text names the design findings a fixer handed over.
  The frozen copy `internal/loomrecipe/testdata/tapestry-rows-before-motif.yaml` is a recorded fixture and was left as it was.
- F8 (`contracts/stencils/burler/burler-step-fix.md`), commit `burler: fix F8`:
  the report's prose sections list `Handed to the parent`, and the deferral paragraph sends a design finding no fix round can build to the hand-over rule where it is rendered.
- F9 (`internal/loomcli/circling_test.go`), commit `loomcli: fix F9`:
  the fakes and expected substrings read `findings the parent rules on are`.

Self-check follow-ups, four more commits:

- `shedadapters: fix fix-proposal/1, fix-code-consistency/2`:
  `carriedHandedReason` stops at a link the parent ruled in scope (`InScopeFindings` of that round), so a finding the fixer already took as work is not escalated again.
  The `BuildRoundContext` doc reads as one rule.
  `TestBuildRoundContext` gained the row `RoutedLetsTheCarryOfAHandedDesignFindingTheParentRuledInScopeLapse`, and both carry rows share the closure `handedThenCarried`.
  Red-checked: making the `slices.Contains(ruledInScope, ...)` test never match failed that row with `F3 ... Held:true`.
  The break was restored and `git diff` was empty.
- `loomcli: fix fix-code-consistency/1`: `circlingWayInScope` says "findings the parent rules on".
- `loom: fix fix-proposal/3`: the arbiter's `## Your rulings` text names handed design findings.
- `recipes: fix fix-proposal/4`: the spec says a handed design finding "escalates first with cause `decision`".

## Disputed

- `premise false`, fix-code-correctness 1 (a finding counts as handed although its class differs):
  a carried finding keeps its class, since the round check refuses a carry that changes it (`internal/burlerengine/roundcheck.go:257` calls `carriedFinding`), and the lens states nothing goes wrong in practice.
- `premise false`, fix-code-correctness 2 (`withCarriedHanded` writes into its argument):
  every caller passes a map no one else holds (`internal/shedadapters/bouncerdecision.go` `handedFindings`, `internal/shedadapters/roundcontext.go` `BuildRoundContext`), and the lens states there is no aliasing bug.
- `premise false`, fix-proposal 2 (an unreadable ledger no longer sets `unreadable` when a finding is handed):
  `routeDecisions` receives a ledger already parsed (`internal/shedadapters/bouncerdecision.go:175`, called at `internal/shedadapters/bouncer.go:1072`), so an unreadable ledger fails before this branch.
  Only a second read racing a deletion reaches it.
- `premise false`, fix-proposal 5 (the F5 rows read the machine gate layer):
  `scoper` is a guard key that only the hub file sets (`internal/gateslot/config.go:297`), so a machine file cannot change the expected values.

## Deferred

None.

## Rulings

No ruling reached this round.

## Self-check

Forks: fix-code-correctness, fix-code-consistency and fix-proposal all returned a report.
Reports are saved beside this file as `round-1-fixer-report.lens-<lens>.md`.

- fix-code-correctness, LOW, carried class differs: disputed, premise false.
- fix-code-correctness, LOW, map written by `withCarriedHanded`: disputed, premise false.
- fix-code-consistency, LOW, `circlingWayInScope` still says "decision findings": fixed.
- fix-code-consistency, LOW, `BuildRoundContext` doc reads as two statements: fixed.
- fix-proposal, MEDIUM, carry chain re-escalates a finding ruled in scope: fixed.
- fix-proposal, LOW, unreadable-ledger signal dropped on a handed round: disputed, premise false.
- fix-proposal, LOW, arbiter `## Your rulings` names decision findings only: fixed.
- fix-proposal, LOW, spec says the cause stays `decision` "whatever" the entries: fixed.
- fix-proposal, LOW, F5 test reads the real machine layer: disputed, premise false.
