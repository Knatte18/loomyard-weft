---
dispositions:
  - id: F15
    disposition: fixed-differently
    reason: "The proposed list names boardengine.RootSubject, but landingshedAllowedImports (internal/landingshed/seam_enforcement_test.go) has no internal/boardengine and ownerHaltReason writes the literal root (internal/landingshed/finalize_owner.go:162), so that literal stays in landingshed and is handed in as a fact. The list is also worded as examples, with mode values and a declared error's text added."
  - id: F16
    disposition: fixed-differently
    reason: "Added to the proposal: the three moved builders hold the one body of their setup, the byte-for-byte claim covers only their calls because TestOwnBranchPlumbing also calls newRepo (internal/gitrepo/ownbranch_integration_test.go:31), and the instruction for the failed-record test's own builder calls is kept."
---

## Changes

- `_lym/plan/00-overview.md`, decision staged facts for every moved rule: a moved rule declares no name another package owns; the caller hands each one in as a fact (F15).
- `_lym/plan/00-overview.md`, decision the push tracking writes of `7fb00112a`: the three builders move onto the rig and keep their old names as bindings (F16).
- `_lym/plan/02-landingcore-finalize-steps.md`, the `Stop` bullet: the caller hands each halt kind name in, so the core declares none (F15).
- `_lym/plan/23-gitrepo-cut.md`, step 3: `NewBareRemote`, `NewRepoWithRemote` and `CloneFromBare` move into the rig, and `push_test.go` binds the old names to them (F16).
  The card's Edit list names the whole `internal/gitrepo` package, so these members are not listed one by one.

The merge of `7fb00112a` over the result was not run.
Its `push_test.go` hunks and its `cloneFromBare` call change were read with `git show`, and none of them lies on a line card 23 now edits.
No test was added or changed, so there was nothing to red-check.

## Self-check

- fix-consistency, MEDIUM, `boardengine.RootSubject` cannot be filled: fixed with my own change, the literal stays in `landingshed`.
- fix-consistency, LOW, overview wording covers fewer builders than card 23: fixed.
- fix-claims, MEDIUM, `newRepo` contradicts the byte-for-byte claim: fixed.
- fix-proposal, LOW, same overview wording: fixed, merged with the fix-consistency entry.
- fix-affected-set, MEDIUM, `newRepo`: fixed, merged with the fix-claims entry.
- fix-affected-set, LOW, the name list reads as complete: fixed, it now says "names such as".

## Disputed

## Deferred

## Handed to the parent

## Rulings
