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
---

## Changes

- **F1:** `autonomy-answerer.md` hands every raddle approval ask on to the orch.
  `orch-role.md` says how to handle that ask when it arrives as an `[autonomy] question` forward.
  The unverified fact holds: `writeForward` quotes `item.Line`, which is the whole message body, minus a trailing autonomy stamp.
- **F2:** `_lym/landing/summary.md` reads `**Door:** one-way`; `lym loom validate-description` passes.
- **F3:** the header of `raddleverbs.go` names both approvers.
- **F4:** the recipe header covers the parent's approval.
- **F5:** removed the parent-mode phrase block from `TestRaddleTable`, with a `Loosened-Check` trailer.
  Red-checked by making the `RaddleModeParent` case of `raddleModeRules` unreachable:
  `FirstSessionParent`, `ReturnParent`, `FirstSessionAuto` and `ReturnAuto` failed on the other-mode check.
  The test does not catch a rewording inside the parent text, since it takes that text from `raddleModeRules`.
- **F6:** the raddle stencil says "in any mode".
- **F7:** the overview says "its approver".

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, MEDIUM, the overview's list of the answerer's hand-on cases lacked the raddle ask: fixed.
- fix-consistency, MEDIUM, the new `orch-role.md` sentence clashed with the rule to follow a forward's instruction:
  fixed, now worded as how to carry out that instruction.
- fix-consistency, LOW, the change description lacked the answerer and forward changes: fixed.
- fix-proposal, LOW, line 1 of the recipe header still named the operator's approval: fixed.
- fix-affected-set, MEDIUM, the `halts` descriptions in `beamsetting.go`, `dobbyengine/config.go` and
  `dobbyengine/template.yaml` still sent a raddle split's approval to the operator: fixed.
- fix-affected-set, MEDIUM, the proposal spec left parent mode out of the approval-hash rule: fixed.
- fix-affected-set, LOW, "the operator approves" in `seed.go`, the glossary and the recipe header: fixed.
  The same wording in `recipes.go`, `arbiterprompt.go` and the spec's `type` rule is fixed too.
  The `TestRecipeKeyedWiring` string follows the arbiter text and failed on the `Raddle` row before the code changed.

The last tier-0 run over the touched packages and `./contracts/...` passed.
The one edit after it wraps a comment in `seed.go`; the comment lint and a build of that package pass.

## Disputed

## Deferred

## Rulings
