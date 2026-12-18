---
round: 1
focus:
  - "internal/gatecli/detachfixer.go: after the cold fixer returns, is everything it left uncommitted (tracked edits and new untracked files) committed as the card's (fix) commit before the card's own commit, and does a failed commit or a clean tree behave correctly? Does the cardfixer_test.go case fail without the change?"
  - "contracts/stencils/gatefix/gatefix-body-card.md and webster-fragment-card-fixer.md: does the stencil wording agree with what detachfixer.go does (who commits, what is refused), and do the doc.go comments in gatecli match?"
  - "internal/weaverengine/skew.go and run.go: does a stencil or config skew in a Weave batch reach the stop as the build-skew class, and does the stop carry only the skew's way forward (restart the driver) and not the generic re-step way? Are other batch stop paths still classed as before?"
  - "internal/shedadapters/weaver.go versus loomengine.ClassifyHalt: is the skew class carried through the adapter so a blocked state with a skew yields build-skew, and do weaver_test.go and run_test.go check the class and the way forward, not just that a stop occurs?"
  - "Scope against the issue text (#487, #485): are both fixes complete, with no call site missed (other fixer paths, other batch stops) and no unrelated change in the diff?"
---

Seed focus for round 1. The decision record holds only the goal; its Scope, Decisions and Rulings sections are empty, so no ruling settles anything yet.
