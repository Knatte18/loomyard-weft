---
dispositions:
  - id: F1
    disposition: deferred
    reason: "No code change remains. The board entry's second Done-when item asks for 2,691 or fewer tier1 git calls in internal/boardengine; the reviewer measured 4,090 against 5,382, and the parent's ruling accepts that figure with no check dropped. The finding closes only when an Added after Discussion entry settles it, which the parent records."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

- **F2** (`bdea37996`): `TestReconcileOrigin_EndedRuns` no longer installs the Bolt replayers at its top.
  Each of its three subtests installs them right after it takes its hub.
- **F3** (`4bcf45749`): `buildOwnerFixture` returns the `*ownerFixture` it builds, the template keeps it,
  and `newOwnerFixture` derives each copied path from it with `filepath.Rel`.
- **Self-check, F3** (`138fc21f9`): the forward-slash comment sits on a new `originURL` value,
  which the remote add and the clone both take.
- **Self-check, F2** (`7a40e08a3`): `newReplayedHub` and the ended-set test copy their hubs before they install the replayers.

No test was added and no assertion changed, so no test was red-checked.
On the final tree, `lym gate test ./internal/boardengine --tier 1` passed 1,406 tests,
and `lym gate test --guards ./internal/boardengine` passed.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, the forward-slash comment left above the line that keeps the native path: fixed.
- fix-code-consistency, LOW, two further sites that install the replayers before they copy a hub: fixed.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

- **F1**: waits on an Added after Discussion entry from the parent that accepts 4,090 tier1 git calls in place of the halving.

## Handed to the parent

None.

## Rulings

None reached this round.
The ruling F1's `fix` key quotes predates it, and it leaves nothing to build.
