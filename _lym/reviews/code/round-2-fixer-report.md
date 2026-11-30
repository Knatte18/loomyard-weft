---
dispositions:
  - id: F1
    disposition: deferred
    reason: "The parent ruled it out of scope (creel #4097): the in_scope entry in round-1-circling-decision.md was recorded in error, and the finding is filed as board note plan-ahead-rename-old-side for a later task."
---

## Changes

Nothing fixed: the tree matches `4de5a55c7`, the head before this round.

An exemption for F1 was committed before the parent's mail arrived, in `1c2351399` and `aee89bfb9`.
One further commit reverts both, with a `Loosened-Check` trailer for the removed Rename rows of `TestValidatePlan_AheadMemberGlyph`.
The comment lines the gate findings named came from that change, so the revert removes them.

The gate over `internal/loomshed`, `internal/planglyph`, `internal/planparser`, `internal/loomengine` and `contracts/...` passed in tier0 after the revert.

## Self-check

The forks checked the exemption before it was reverted, so no change made for their findings remains.

- fix-code-correctness, MEDIUM, a snapshot of a built dependency carries no declaration head: fixed, then reverted.
- fix-proposal, MEDIUM, the same defect: fixed differently, then reverted.
- fix-consistency, MEDIUM, `loom-plan-spec.md` still said the `Old` side must resolve against the tree: fixed, then reverted.
- fix-consistency, LOW, unqualified `gates.go` and `partcheck.go` comments: fixed differently, then reverted.
- fix-consistency, LOW, ambiguous stencil sentence: fixed differently, then reverted.
- fix-consistency, LOW, self-contradicting `renameDeclSource` doc comment: fixed, then reverted.
- fix-affected-set, LOW, the `gates.go` and `partcheck.go` comments: fixed differently, then reverted.

## Disputed

## Deferred

- F1, by the parent's ruling.
  For the board note `plan-ahead-rename-old-side`:
  - `loom-plan-checks-spec.md` and `loom-fragment-plan-ahead.md` still say a glyph a snapshot plan creates passes, with no `Rename` exception, while the gate refuses such a rename with `rename-old-unresolved`.
  - A fix cannot rest on the snapshot's declaration head alone: `rewriteBulletLine` collapses a Create declaration to a plain glyph once the dependency binds it.
  - The reverted commit `aee89bfb9` derives the new declaration from the old glyph instead, and passed the gate.

## Rulings

- F1 (round 1's F4), creel #4097 from `ly:orch`: do not build the exemption, and leave `handle.go` and `internal/planparser` as they were before this round.
  Carried out by reverting this round's whole change, tests and docs included.
  The mail also allowed fixing the unreadable-snapshot way-forward errors in `internal/loomshed/aheadscope.go` if this round raised them; it does not.
  Answered with reply `#4098`.
