---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Fixed as proposed except in one test detail: with OpenBlockingDecisions gone, the two refusal rows the fix asks for in TestCirclingVerb_Refusals hold identical inputs and expectations, so they are one row, not two."
---

# Round 2 fixer report

## Changes

- **F1 (fixed differently)**, commit `769b10492`.
  - `internal/loomcli/circling.go`: `unattendedAcceptHold` tests `facts.OpenBlocking` directly.
    The class-decision sentence is gone from its doc comment, from `circlingVerb`'s doc comment and from the accept verb's Long help.
    The package comment did not state it.
  - `internal/shedadapters/escalationfacts.go`: `EscalationFacts.OpenBlockingDecisions` and the loop filling it are deleted, after a search found the deleted block as its one production reader.
  - `internal/shedadapters/escalationfacts_test.go` and `internal/loomcli/circling_test.go`: the field is dropped from the fixtures.
    The unattended accept of a decision escalation with open BLOCKING findings is now a refusal row wanting `open BLOCKING findings (f1, f2)`.
  - `_lym/landing/summary.md`: the class-decision sentence is deleted, and `lym loom validate-description` passes.
    The `Unattended accept verb` bullet had no matching clause.
  - Not made: keeping both the moved row and the changed row as two refusal rows, since the second would repeat the first.
  - The commit carries two `Loosened-Check` trailers.

`lym gate test` on `internal/loomcli`, `internal/shedadapters` and `contracts/stencils` passed after the last change, at tier0 only.
The tagged tiers were not run.

## Self-check

- fix-code-correctness: no findings.
- fix-affected-set: no findings.
- fix-consistency, MEDIUM, no test left of an unattended accept passing a Bouncer round: fixed as proposed, commit `1b69356f4`.
- fix-proposal, MEDIUM, the decision escalation brief offers an accept that the verb refuses under `unattended`: fixed with own change, commit `03df2e137`.
  `contracts/stencils/bouncer/bouncer-fragment-decision.md` now states what the accept verb refuses under `unattended`.
  The report proposed no concrete change.
  Its sibling point, the `BouncerConfig.EscalateDecisions` comment, is left as it is: it describes what the Bouncer does with a recorded accept, which the verb's refusal does not change.

## Disputed

None.

## Deferred

None.

## Rulings

None.
