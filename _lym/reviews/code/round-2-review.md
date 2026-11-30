---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "Every place the round named now calls the revision the task's merge base with the parent read before the merge-in: the parent tip last merged, or the fork point when no merge came before. That matches what readMergeBefore reads through deps.MergeBase. The summary's Bounds say which earlier merge-ins gate and which do not."
  - id: F2
    status: resolved
    answer: "The new table in TestGateTest_Scopes reaches each branch, and each row fails if its branch is removed. Without the no-tier0 check, the row 'no kept tier is tier0' gets a derivation line and a guard invocation. Without the scoper check, the 'none' row narrows tier0 to ./other. Without the inert check, the inert-from-revision row loses its inert line. Without the precedence check, the inert-from-merge-base row runs tier1 and the guard step. Without the fallback check, the non-ancestor row runs tier0 empty instead of whole. The rows passed under lym gate test --tier 1."
  - id: F3
    status: resolved
    answer: "computeScope now prints that explicit targets replace the scope, so --tier0-base narrows nothing. The Finalize log, landingshed's doc.go, gateAndFix's doc and PATTERN-gate-slot.md all say a darn tree-scoped call keeps its targets. An empty darn call still returns before Tier0BaseCall appends anything."
  - id: F4
    status: resolved
    answer: "The summary-line sentence is back. The three phrases tightened to fit the size cap ('Scope card needs', 'default tier0', 'tiers run') keep their meaning, and no other sentence of the review base's Long text was dropped or weakened."
  - id: F5
    status: resolved
    answer: "The door is one-way. At the review base, passedByAnotherCall excludes only the key's own call and DiffCall of it, so it reads the key's own call with --tier0-base added as another verify's pass. The summary says this. The blast radius 'landing' covers what the diff can break."
  - id: F6
    status: resolved
    answer: "doc.go now says that a call which narrows tier0 records form base for every listed tier, and that a call running every tier whole records all. That matches what tier0BaseScope and allScope return."
---

No new BLOCKING finding on a changed hunk.

The diff makes the change the parent's added entry asks for.
When Finalize's merge-in brings parent commits and the key has scope all, tier0 runs over the diff from the merge base read before that merge, and tier1 and tier2 run whole.
The upkeep gate is unchanged.
The summary states where tier0 still runs whole, and it states that no scheduled whole tier0 run on main exists.

Checked this round:

- `mergeInBase` is set at each merge-in, together with `mergedUpToDate`.
  The batch-gate and `failAsCulprit` paths gate through `fz.gate`, not through `gateAndFix`'s copy, so they never carry `tier0Base`.
- `darnTreeScope` appends targets without a `--`, so `Tier0BaseCall`'s rule against a `--` holds.
  For an empty darn call, `gateCall` returns before anything is appended.
- In `TestFinalize_NarrowsTheGateToTheDiff`, the rows for a merge that brought commits fail if the tier0 branch in `gateAndFix` is removed.
- `lym gate test --tier 1 ./internal/gatecli ./internal/landingshed`, filtered to the touched tests, ran 90 tests: 88 passed, 0 failed, 2 skipped.
