# Finalize runs tier0 over the merged change when the parent moved

`docs/research/gate-cpu-study.md` found that Finalize's tier0 runs every package of the module, 104 s at the median.
Finalize already narrows its gate when its merge-in brings no parent commits and another verify passed the same tree.
This change narrows tier0 in the other case too, when the merge-in does bring parent commits.

## What changes

- `lym gate test --gate <key> --tier0-base <rev>` is a new flag for a key of scope `all`.
  tier0 runs over the packages that the diff from `<rev>` to the working tree reaches, and the key's other tiers run whole.
  The guard step runs the tier0 guard tests outside that set.
  Under a scoper other than `go`, or when the key's kept tiers hold no tier0, every tier runs whole.
  The flag is refused without `--gate`, beside `--diff`, and beside a key of another scope.
- When Finalize's merge-in brings parent commits and its key has scope `all`, Finalize runs its call through `gateslot.Tier0BaseCall`.
  The revision it names is the task's fork point before that merge: the merge base with the parent, read just before merging.
  The diff from there holds the run's own change and every parent commit since the fork.
  A break between two changes that each passed alone therefore still reaches tier0.
  tier1 and tier2 run whole, as before.

## Design decisions

- Only tier0 is narrowed, as the study proposed. The slower tiers keep their whole runs at landing.
- The fork point is the merge base already read before each merge-in for the merge record.
  So after a retry when the parent moved again, the base is the tip merged on the previous pass,
  and the diff still holds the run's change and the parent commits since.
- A pass recorded for the key's own call with any added flag no longer counts as another verify's pass of the tree,
  so neither narrowed form can open the other.
- After a failed narrowed gate, the fixer's re-run uses the key's own call, so it runs whole, as with `--diff`.
- The upkeep gate is unchanged.
  This hub's config holds no `upkeep` key, and the template's runs only tests marked for it.
  tier0 still runs whole at every `adopt` gate, and at a Finalize with an unmoved parent and no other verify's pass of the tree.
  No scheduled whole tier0 run on the main branch exists.

## Bounds

- A narrowed landing can miss a tier0 test that the import graph cannot reach from the merged change, unless it is a guard test.
  A test that reads another package's files is one example.
- The landing trusts the parent's tip as it stands, including a tip an earlier narrowed landing made.

## Tests

- `TestGateTest_Scopes` gains a row: `--tier0-base` runs tier0 over the diff from the named commit,
  and tier1 runs whole, beside the guard step.
  It also checks the refusal beside a key of scope `diff`.
- `TestGateTest_RefusesBeforeResolvingTheHub` gains rows for `--tier0-base` without `--gate` and beside `--diff`.
- `TestFinalize_NarrowsTheGateToTheDiff` gains rows for a merge-in that brought parent commits:
  with a fork point read, with none, under a key of scope `diff`, and after a failed narrowed gate.

No timing of a narrowed landing was measured.

## Merge danger

**Door:** two-way
**Blast radius:** landing
