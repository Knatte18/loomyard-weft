# Card gate runs the higher tiers whose test files the change edits

A card gate lists tier0 only, so a card that broke an integration test still passed it.
In the case behind this change, a card renamed a setting's values.
An integration test wrote and expected the old value through table rows, and the card's target list left that test out.
Only a tier1 run started by hand over the packages with edited integration tests found the failure.

A `--card` scope under the `go` scoper now also runs each higher tier whose test files the change edits in one of the scope's packages.
That tier runs over those packages, after the listed tiers and before the vet runs.
A card that edits a package's integration tests now runs that package's integration tests at its own gate,
so a test there that the card's targets miss still fails before the commit.

## Design decisions

- **Which tiers.** A tier is added when it is declared above tier0, is not manual, and no listed tier is or covers it.
  Its run must also narrow to packages:
  a tier whose command takes no targets, one with `carry: false`, every tier of a `--no-carry` call,
  and a tier whose command lacks `{args}` when the call has words after `--` are left out instead of running whole.
  Manual tiers spend tokens or reach the network, so a card never starts them.
- **A test file's tiers.** They are the tiers its functions name in an opening `tiergate.Require` call, the form this repository's tests use.
  A file with no such call has the `tierN` tag its build constraint names.
  A deleted file or one that does not parse adds nothing, since the listed tiers' compile reports it.
- **The change read.** The edited files come from the diff the card scope already reads for watched tests:
  the merge base with the parent branch to the working tree, untracked files included.
  With no parent branch or an unreadable diff, nothing is added.
- **Covered packages.** A package that a higher edited tier covering the lower one also runs is left to the higher tier,
  so a package is not run twice.
- **Run, not warn.** The other option was a warning when a card edits integration tests and only tier0 ran.
  A pass already closes with a line naming the tiers it did not run, and that line did not stop the original case.
  Running the edited packages' tests costs one narrowed tier run, and it catches the break where a warning only reports it.
- **Not-run line.** An edited tier's run counts as running that tier, so the closing line that names the tiers a passing card call did not run leaves it out.
  The run record's tier list holds it too.
- **Bound.** An integration test that the card breaks in a package where the change edits none of that tier's test files still waits for the batch gate.
- **Target lists.** The long target list that compacted the implementer's context several times was a related symptom.
  Changing how a plan's targets are listed is a planning change outside the gate, and this change leaves it alone.
- **File move.** `tagTiers` and `tagAddsFile` move from `scope.go` into the new `cardtiers.go`, beside the new selection.
  That brings `scope.go` under the 1000-line cap, so its ratchet entry goes.

## Tests

- `TestWithEditedTiers` (tier0) covers the selection:
  a `tiergate.Require` file, a tag-only file, a file naming two tiers, a covered package across modules,
  and the cases that add nothing.
  Those are a tier0 file, a file that is not a test, a file outside the scope, a listed, covered, manual or untargetable tier,
  `{args}` missing beside words after `--`, `--no-carry`, a deleted or unparsable file, and unread changes.
- `TestPlanTierRuns` gains a row placing an edited tier's run after the listed tiers and before the vet runs.
- The `--card` steps of `TestGateTest_CardScope` that edit a tier1 test file now expect the tier1 run over that package.
  One also checks the stderr line naming it and the shorter not-run line.
  `TestGateTest_GreenCarry` and `TestGateTest_VetFailureNamesTheVetRun` follow the extra run.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
