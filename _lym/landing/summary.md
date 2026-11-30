# Finalize narrows tier0 when its locked merge-in brings parent commits

`docs/research/gate-cpu-study.md` reports that Finalize's tier0 runs every package of the module, 104 s at the median.
Finalize already narrows its gate when its merge-in brings no parent commits and another verify passed the same tree.
This change narrows tier0 when the merge-in under the parent lock does bring parent commits.
It trades some tier0 coverage at landing for time.

## What changes

- `lym gate test --gate <key> --tier0-base <rev>` is a new flag for a key of scope `all`.
  Under the `go` scoper, tier0 runs over the packages that the diff from `<rev>` to the working tree reaches,
  followed by the guard step for the tier0 guard tests outside that set.
  The key's other tiers run whole.
  Every tier runs whole under another scoper, with no tier0 among the kept tiers,
  or when the package set cannot be narrowed, such as for a `<rev>` that is no ancestor of HEAD.
  The flag is refused without `--gate`, beside `--diff`, and beside a key of another scope.
  Explicit targets replace the key's scope, so the flag narrows nothing there, and the call says so.
- When Finalize's merge-in under the lock brings parent commits and its key has scope `all`,
  Finalize adds the flag through `gateslot.Tier0BaseCall`.
  The revision is the task's merge base with the parent, read just before that merge:
  the parent tip last merged into the task, or the fork point when no merge came before.
  The diff from there holds the run's whole change and the parent commits brought by that merge,
  so a break between two changes that each passed alone can still reach tier0.
- A darn Finalize's tree-scoped call keeps its targets.

## Design decisions

- Only tier0 is narrowed. tier1 and tier2 run whole, as before.
- A recorded pass of the key's own call with any added flag does not count as another verify's pass of the tree,
  so a `--tier0-base` pass cannot open the `--diff` narrowing.
- After a failed narrowed gate, the gate run that follows the fixer uses the key's own call, so it runs whole.
- The upkeep gate is unchanged.
- tier0 still runs whole at every `adopt` gate,
  and at a Finalize with an unmoved parent and no other verify's pass of the tree.
  No scheduled whole tier0 run on the main branch exists.
- The gate over a batch of two or more landings is not narrowed.

## Bounds

- A narrowed landing can miss a tier0 test that the import graph cannot reach from the diff,
  unless the guard step runs it.
  A test that reads another package's files is one example.
- Parent commits that an earlier merge-in brought are outside the diff.
  A break between them and the run's change reaches tier0 only through the packages the diff reaches.
  This includes commits brought by the merge-in Finalize makes with the lock free, which runs no gate.
- When that lock-free merge-in already brought the parent commits and the parent has not moved since,
  the merge-in under the lock is up to date and `--tier0-base` is not used.
- The landing trusts the parent's tip as it stands, including a tip an earlier narrowed landing made.

## Tests

- `TestGateTest_Scopes` covers the narrowed call and the refusal beside a key of scope `diff`.
  It also covers no tier0 among the kept tiers, a scoper other than `go`, an inert-only diff,
  and a revision that is no ancestor of HEAD.
  No test runs `--tier0-base` with explicit targets.
- `TestGateTest_RefusesBeforeResolvingTheHub` covers `--tier0-base` without `--gate` and beside `--diff`.
- `TestTestRequestWords_MainPackages` covers carrying the flag to the detached runner.
- `TestFinalize_NarrowsTheGateToTheDiff` covers a merge-in that brought parent commits:
  with a merge base, with none, under a key of scope `diff`, and after a failed narrowed gate.

No timing of a narrowed landing was measured.

## Merge danger

The door is one-way because of the verified-tree record.
A binary from before this change counts a recorded `--tier0-base` pass of the key's own call as another verify's pass,
so a Finalize that runs on that binary over such a tree can narrow with `--diff`.

**Door:** one-way
**Blast radius:** landing
