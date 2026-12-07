---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposed text has the orch read the tasks the line names, which does not order drafts offered together, and says nothing of two members of one project; the stencil now has the orch add each open draft it released from another offer that shares a module label, and order such members of a project."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The proposed \"landing line\" is the name contracts/orchrole/orch-role.md:259 gives a line the orch puts to the operator; the example reads \"landing notice\" instead."
---

# Round 1 fixer report

## Changes

- F1: `offerDrafts` keeps a recorded offer while the board holds its slug as a draft task or a project with draft members (`namesDraft`).
- F2: `planOffers` offers a project only when `offered` also answers true for the project.
  The unverified fact holds: `TaskSettingChainFromBoard` resolves a project entry as a place of its board values.
  `internal/autonomyengine/doc.go` and `docs/overview.md` state the condition too.
- F3, F4: the draft-offer stencil keeps the existing `depends_on` and orders drafts that share a module label.
- F5: the change description's door reads one-way.
  Its offer-map, qualification and test sentences follow F1 and F2.
  `lym loom validate-description` passes.
- F6: the release test asserts that `blocked` is offered with no module-label wait.
- F7: `contracts/orchrole/role-slack.md` names the landing notice.

Tests, all in `TestModule_OffersTheReleasableDraftTasksToTheOrchAtFull`, each red-checked and restored:

- F1: with the carry-over disabled, `lone` was offered a second time.
- F2: with the project's level check removed, `proj` was offered before `slow`.
- F6: with the `reaches` check removed, the offer of `blocked` named `blocker` as a wait.
  The assertion matches `blocked shares a module label`, since the stencil text in the same file holds the shorter phrase.

Tier 1 passes for `./internal/autonomyengine`, `./contracts/...` and `./internal/orchengine`.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW (`doc.go` and `overview.md` omit the project's own level): fixed.
- fix-affected-set, LOW (the same two sites): fixed.
- fix-proposal, MEDIUM ("landing line" clashes with the orch role): fixed.
- fix-proposal, LOW (the change description's "park included"): fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
