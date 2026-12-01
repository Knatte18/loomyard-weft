---
dispositions:
  - id: F1
    disposition: deferred
    reason: "The whole check was done and 85 more net lines cut, but the review-range net is still +47, so 48 more net deleted lines would be needed. No further duplicate was found. summary.md lists each file checked and what its tests alone pin, as the fix key's fallback asks. Accepting the shortfall is the parent's ruling."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "Took the guard, but kept the --allow-empty commit and added a second commit that empties only on origin's tip, since turning the first one would have dropped the only check of a commit empty before the replay. The all-empty weft case is listed as given up in summary.md."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

# Fixer report, code review round 1

## What changed

Commits: `1c112c8fa`, `d286bc53a`, `6dd0ed607` (empty, one `Loosened-Check:` trailer).
Net over `be3f23f2..HEAD`: 65 added, 342 deleted, -277.

- F1, F2: cut `TestHealthy_RealDirNotAJunction`, the prime and run-scope weft write lock rows of `TestReconcileOrigin_Moves`
  (the Bolt push lock case is now a single subtest), and the anchor-fallback precondition in `reconcile_empty_anchor_integration_test.go`.
  `summary.md` states the check file by file.
- F3: `TestRecordsReplay`'s first subtest now also drops a commit that empties only on replay.
  The unverified fact holds: the replay lists it in `Dropped`.
- F4: `summary.md` answers the binding-detail clause, the moved by-entry replay cases and the net-growth item.
  Two things differ from what the earlier text said.
  `TestCommand_ReconcileLeavesAMissingWarpBindingUnrecorded` does guard that an unbound hub's binding stays untracked.
  `TestBoltReplayers` asserts some outcome lists of a by-entry replay.
- F5: table and sums re-measured with `git diff --numstat` at the final HEAD.
- F6: the seed-drop cover is described as non-conflicting, and the lone conflicting seed case is listed as given up.
- F7: every row of the layout refusal table now checks the records store's directory.
  The unverified fact holds: all four rows pass with it.
- F8: header line corrected.

Red checks, each with the covered code broken in the working tree and then restored:

- `TestRecordsReplay`, first subtest: with the unmoved-HEAD drop disabled in `cherryPickOnto`,
  it failed with the emptied commit listed in `Replayed` and missing from `Dropped`.
- `TestOneRepositoryPairTips_RefuseARecordsStoreThatLostItsFetchRefspecs`: with the directory altered in `RecordsLayoutMessage`,
  all four rows failed.
- `TestReconcileOrigin_Moves`, Bolt push lock subtest: with the Bolt push lock path altered in `tryRecordsLocks`,
  it failed with state `level`, want `busy`.

`lym gate test --tier 1 ./internal/fabricengine` passed on the test code as committed
(1868 discovered, 1867 passed, 1 skipped).
`lym loom validate-description` passes.

## Self-check

- fix-consistency, MEDIUM (headline contradicts the kept direct rows): fixed as proposed.
- fix-consistency, LOW (double negative in the given-up list): fixed as proposed.
- fix-proposal, LOW (gap argument for keeping rows, same site as the MEDIUM above): fixed as proposed.
- fix-proposal, LOW (the CLI test does not guard the binding write): fixed as proposed.
- fix-affected-set, LOW (Bolt `Conflicts` list unanswered): fixed as proposed.
- fix-code-correctness, LOW (missing `Loosened-Check:` trailer): fixed as proposed.

## Disputed

None.

## Deferred

- F1: the earlier part's review-range net stays at +47 (+324 - 277).
  The parent decides whether to accept it, or to name tests that may be cut although each alone pins something.

## Rulings

None.
