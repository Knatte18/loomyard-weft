---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Fixed as proposed, except that the hardener rubric keeps its sentence that a case the drive found no fault in is never a missing-test finding, which is its own severity rule and does not restate the fragment; without it an untested path could keep a campaign from converging."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The include sits in loom-template-discussion-chair.md, not loom-template-discussion.md: the chair includes the latter as a block, and a block's plain includes are not read. The Discussion-Write rubric's two pointers are unchanged."
  - id: F4
    disposition: fixed-differently
    reason: "Added the proposed includes and one more in gatefix-body-card.md, which fixes failing tests too. The three claim sites now name no complete set of readers, because the arbiter's fix (loom-fragment-arbiter-fix.md) may touch tests and renders without includes."
---

## Changes

- F1: `refusal-spec.md` reaching tests, `burler-fix-check-rubric.md` and `harden-rubric-review.md` point at the fragment.
  The lens texts in `internal/lenses/template.yaml` and `sets/*.yaml` name the stencil, with `lym stencil list` for its path.
  `PATTERN-refusal-way-forward`'s background and its `PATTERN.md` index line held the same copy and were reduced too.
- F2: the study's preamble and index entry record that job 4 landed, with status still `open`.
- F3: the Discussion-Write chair includes the fragment.
- F4: the webster implementer and verify fixer, weaver batch and verify fixer, landing fixer, the darn, guards and card gate fixers, and the sampler agent include the fragment.
- `_lym/landing/summary.md` is corrected for these changes, including the sentence on how the raw rubric readers get the rule; `lym loom validate-description` passes.

Tests:

- `TestConfigTemplate_DecodesAndIsSelfConsistent` (tier0): the `coverage` lens pin moved from the restated sentence to the fragment's name.
  It failed with the pointer replaced by `BROKEN`, both for the first pin (a relative path) and for the final one (the name).
  Both commits that changed the pin carry a `Loosened-Check` trailer.
- No test was added.

Gate: `lym gate test --guards` passed over the changed packages and the packages that render the changed stencils.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, MEDIUM, claim that every writing brief includes the fragment (arbiter left out): fixed differently, the claim is dropped at all three sites instead of wiring includes into the arbiter's renderer.
- fix-code-consistency, LOW, `row-validity` lens restates the rule: fixed.
- fix-proposal, MEDIUM, hardener severity rule dropped: fixed.
- fix-proposal, LOW, same arbiter claim: fixed differently, merged with the consistency finding.
- fix-proposal, LOW, lens texts give no resolvable path: fixed, the lenses name `lym stencil list`.

## Disputed

## Deferred

## Rulings
