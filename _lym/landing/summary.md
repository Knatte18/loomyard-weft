# Fix three card gate defects: fixer reply, formatting, test count

A red `lym gate test --gate card` call hands its failure to a cold fixer and then runs again.
This change fixes three defects around that call.

- **The fixer's reply no longer reads as part of the re-run's result.**
  The reply is written before the re-run, so it could say that the gate did not run while the same output listed passing tier runs.
  A line above it now says that it describes the earlier, failed run, and that the run reported above decides the result.
- **The files the fixer leaves are formatted before the re-run.**
  Source files the fixer committed are formatted in a commit of their own, "Format the changed source files".
  Files with uncommitted changes are formatted in place and stay uncommitted.
  `gate.format: false` turns this off, as it does the formatting at the end of a row.
- **A card gate call no longer fails on tests that a later card deletes.**
  A call over uncommitted work that does not name the plan's last card passes a risen test count with a notice on stderr.
  The call over the batch's committed cards still fails on the rise.

Closes #533
Closes #534
Closes #535

## Design decisions

- The call that ends a batch also uses the `card` key, so the key cannot tell it from a single card's call.
  The state of the worktree can: a card's call comes before its commit, and the batch's call after the last one.
- The notice does not look at whether the later cards really delete tests.
  A rise that no later card brings down is found at the batch's call instead of the card's.
- The formatting covers every uncommitted source file, including the implementer's own, since the fixer edits those files too.
  A formatting failure is logged and never fails the call.

`TestFormatFixerEdits_KeepsTheCardsWorkUncommitted` is a new top-level test in `internal/gatecli`.
No test of the package covered what formatting does to committed and uncommitted files in a real repository.

## Merge danger

**Door:** two-way
**Blast radius:** card-gate
