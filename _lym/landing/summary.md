# Describe row: undo a stray edit before the turn ends

Finalize refuses a worktree that holds an uncommitted or untracked path.
A stray one-line edit of `internal/gatecli/doc.go`, left on top of the code-review fixer's commit, blocked Finalize,
and no role of the run could commit or drop it.
The Describe lead runs after code review and never commits, so a leftover edit of its own would block Finalize the same way.

Every recipe's Describe row now runs a `clean` gate ahead of the `description` gate, three attempts each.
The gate holds the lead's turn end while the worktree has any uncommitted or untracked path.
Its findings name every path and tell the lead to put each changed file back as the task branch holds it,
delete each file it created, and never commit.

## Changes

- `loomshed.NewUndoCleanGate` wraps `NewCleanGate` and fails on the same paths, but words the finding as an undo request instead of a commit request.
- `shedrecipe.describeEntry` swaps the `clean` entry of the Describe row's gate list for `NewUndoCleanGate`.
  The other rows keep `NewCleanGate`, since they may commit.
- The darn, hardener, jacquard and sampler recipes list `clean` first in their Describe row's `gates`.
- `landing-template-describe.md` tells the lead to change no file but the description and to name a wrong code comment in the description instead.
  It also says how to undo a change when the clean gate holds the turn end.
- `loomshed/doc.go` and `landingshed/doc.go` describe the new gate and the gate order.
- `TestDarnVerifyBudget` expects the new gate set on the Describe row and checks that every recipe's Describe row runs `clean` before `description`.
  The `tapestry-rows-before-motif.yaml` fixture carries the new entry.
- `TestEscalation_PerchBudgetOneWithAutoAccept` replaces the Describe row with `fakeAlwaysDoneProducer`,
  because the clean gate reads git status in the fixture root, which holds the run's own untracked files.

## Design decisions

- The gate undoes rather than commits: an edit made at Describe lands after code review, so committing it would put unreviewed code into the landing.
- Finalize still blocks on a leftover path.
  The fix covers only the Describe lead's own edits.
  An edit left by another row still reaches Finalize and blocks it; the code-review rows keep the commit-asking `clean` gate they had.

## To check by hand

- The Describe lead's clean gate asks for an undo, never a commit.
  Confirm that is the intended outcome for a leftover edit from a review agent, as against a fix commit named in the description.
- Read the finding text of `NewUndoCleanGate` in `internal/loomshed/cleangate.go` and confirm it never asks for a commit.
- The added tests cover the gate alone (`TestUndoCleanGate`) and the recipe shape;
  none runs a real Describe session end to end.

## Merge danger

**Door:** two-way
**Blast radius:** Describe
