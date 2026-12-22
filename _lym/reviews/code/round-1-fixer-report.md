---
dispositions:
  - id: F1
    disposition: disputed
    ground: premise false
    rebuttal: "`git merge-tree --trivial-merge` is not the merge git performs. The three-way merge `git merge-tree --write-tree HEAD 7fb00112a` exits 0, and the merged `moveTrackingRef` holds the `updateTrackingRefInProcess` write after the switch and before the `update-ref` call."
    evidence:
      - _lym/plan/17-gitrepo-rules.md:40
      - internal/gitrepo/pushdestination.go:135
      - internal/gitrepo/pushdestination.go:158
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed-differently
    reason: "Deleting the function left the rule in the CLI, against PATTERN-fabric-core and plan card 13, which puts it in fabriccore. `RemoveOriginUnreachable` is replaced by `RemoveOrigin`, which answers go on, unreachable or a refusal with its wording, so it decides something and its rows can fail."
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
---

## Changes

- F2: `TestRemover` has the rows `ReconcileErrorRefusesWithNoTeardown` and `LocalReadErrorRefusesWithNoTeardown`.
  Red check: with the `choice.Refusal != nil` return removed from `remove.go`, both failed, the call list holding `teardown`.
- F3: the lock flow runs 4 writer pairs and 4 child push processes again.
  No assertion changed, so no red check ran.
- F4: both comments in `pull.go` dropped the references to `pull_test.go` and to test enforcement.
- F5: the outcome in `no-fake-other-modules.md` and its index entry say that the narrow tests' stand-ins remain.
- F7: `GateResultFacts.TiersListed` carries whether any tier was read.
  Red check: with the case back on `TopTier > 0`, the new row `head takes a top tier of zero` failed.
- F8: the culprit path asks `NextFixStep`.
  The literal is kept to two lines, since the longer form took `finalize_batch.go` past the file length cap.
- F9 (fixed differently): `fabriccore.RemoveOrigin` with three `TestRemoveVerdict` rows.
  Red check: with the rule's two non-nil answers broken, `ARemoteNotConfiguredIsUnreachable` and `AnyOtherRemoteErrorIsRefused` failed.
  The first F9 commit carries a `Loosened-Check` line for the two rows of the removed function.
- F10: the `PathOwnershipFacts` comment says which zero facts raise no objection.
- F11: the three kept `landingshed` tests are listed with their reasons.
- F12: `doc.go` and the header of `broadrig_test.go` name the shared repositories.

Each finding has its own commit.
The gate ran over the changed packages together before the commits, not once per finding.
The last runs, `lym gate test --upto 1 --guards`, passed.

## Self-check

- fix-code-correctness, LOW, the benchmarks record omits the new `TestRemover` rows: fixed.
- fix-code-consistency, LOW, `broadrig_test.go` header keeps the claim F12 narrowed: fixed.
- fix-code-consistency, LOW, the benchmarks record omits the new `TestRemover` rows: fixed, merged with the first line.
- fix-code-consistency, LOW, `remove_test.go` header omits the refused reads: fixed.
- fix-proposal, MEDIUM, F9's deletion moves a fabric rule into the CLI: fixed with my own change, `RemoveOrigin`.
- fix-proposal, LOW, two descriptions of `TestRemover` omit the refused reads: fixed, merged with the lines above.

All three forks returned a report.

## Disputed

- F1, premise false: see the frontmatter.
  Card 17 asks that the move merge onto `7fb00112a`, and the three-way merge is clean with the in-process write kept.

## Deferred

Nothing deferred.

## Handed to the parent

Nothing handed over.

## Rulings

No parent ruling reached this round.

## Outside the findings

`git merge-tree --write-tree HEAD main`, run before this round's commits, reported conflicts in `cmd/lym/filelength_test.go`, `docs/research/README.md`,
`docs/research/no-fake-other-modules.md`, `pattern/PATTERN-leaf-packages.md` and several `internal/landingshed/finalize*.go` files.
`internal/gitrepo/pushdestination.go` merged cleanly there.
The landing's merge of the parent will have to resolve them.
