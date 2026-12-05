---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/loom/loom-template-arbiter.md:182
    summary: The arbiter stencil's general hand-on rule still sends a choice the board entry leaves open to the parent, which contradicts the new tackler hand-back section's line telling the arbiter to take such a choice.
    fix: "In `## When you hand on` (line 182), keep the rule and add the tackler's hand-back as the one exception, for example by appending a sentence: \"A tackler's hand-back is the exception: there you take a choice the board entry leaves open, as `## A tackler's hand-back` says, and hand on only for the cases that section names.\" Leave the new section's line 157 as it is."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/sheddriver/drive_test.go#TestGoDriver_Settle
    summary: No test pins that a seam without TakesHandBack keeps a tackler's hand-back with the parent at full autonomy, which is the only guard for batten runs, whose eligibility returns before the hand-back check.
    fix: "Add one row to `TestGoDriver_Settle`, next to the row \"at halts a tackler's own hand-back goes to the parent with no arbiter call\": `steps: blocked`, `autonomy: stopclass.LevelFull`, `takesHandBack: false`, `tacklerReturns: tacklerOutcome(TacklerVerdictHandBack, 1)`, expecting `wantCalls` `step, tackler, snapshot, snapshot` with no arbiter call, `wantActions` SettleSpawn then SettleHandBack, `wantSettlers` tackler then parent, `wantReports: 2`, `wantParked`, `wantHandBack`, `ExitHandBack`. Unverified: that the row fails once `arbiterTakesHandBack` stops reading `TakesHandBack`; run it red-first by removing that check locally."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md
    summary: The Merge danger section's blast radius `arbiter` names less than the diff can break, since the diff changes the shed driver's tackler routing and the tackler stencil that every shed recipe's run uses.
    fix: "In `## Merge danger`, change the `**Blast radius:**` line to `**Blast radius:** shed`."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md
    summary: "The bullet \"drive.go is split\" says the arbiter side moves unchanged into arbitrate.go, but the moved code changed: TakesHandBack, the Judge signature, arbitrate's TacklerEnvelope parameter, the tackler question and the new settle outcome."
    fix: "In `## Design decisions`, bullet `drive.go is split`, replace \"moves unchanged into\" with \"moves, with this change's edits, into\"."
---

### [MEDIUM] The arbiter stencil gives two opposite rules for a choice the board entry leaves open

**Location:** `contracts/stencils/loom/loom-template-arbiter.md:182`

**Issue:** `## When you hand on` says to hand on "a choice between designs the board entry leaves open".
The new `## A tackler's hand-back` section says to take the tackler's option "even where the board entry leaves the choice open" (line 157).
D6 licenses the arbiter's call within the entry's goal and record, so the new line is right, but the general rule was not changed to except it, and an arbiter reading both sections gets contradictory instructions.

### [MEDIUM] No test keeps a hand-back with the parent when the seam does not take hand-backs

**Location:** `internal/sheddriver/drive_test.go#TestGoDriver_Settle`

**Issue:** Every new row sets `takesHandBack: true`.
For a batten run the `TakesHandBack` flag is the only guard: `Eligibility` returns `battenEligibility` before it reaches the `TacklerHandBack` check (`internal/arbiterstop/arbiterstop.go:94-105`).
A break of the driver's gate would let the batten arbiter resume a run on a scope choice that is the parent's, and no test would fail.

### [LOW] The blast radius names less than the diff can break

**Location:** `_lym/landing/summary.md`

**Issue:** The diff changes `goDriver.tackle`'s routing and `shed-template-tackler.md`, which every shed-driven run uses, not only the arbiter.
The `two-way` door holds: no record format another binary reads changes, the settle outcome is free text that only `SettlementText` quotes, and no config meaning changes.

### [LOW] The change description calls the moved arbiter side unchanged

**Location:** `_lym/landing/summary.md`

**Issue:** `arbitrate.go` carries the move and this change's edits together, so "moves unchanged" is not borne out by the diff.

## Rejected

- code-tests F2 (fold `TestCheckStop_TacklerHandBack` into `TestCheckStop_CarriesAutonomy`): the two pin different behaviours, the carried autonomy level at an awaiting stop against the settlement-table refusal of a hand-back at a blocked stop; one top-level table test for the new refusal is the one test per behaviour.
