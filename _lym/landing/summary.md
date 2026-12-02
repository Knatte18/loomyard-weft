# Cold fixer updates a stale allowlist entry, not product behaviour

A cold fixer that met a guard failing on a stale allowlist entry changed the behaviour of the code the entry allowed.
An earlier commit had moved an allowlisted write to a new file, and the fixer made the guard pass by altering the write.
That change was later reverted and the entry moved to the new file instead.
The fixer now gets the means to see such a move, and a rule to update the entry or report the choice.

Closes #342

## What changes

- The card fixer's prompt lists the commits the branch holds beyond its parent branch, oldest first, so the fixer can see what earlier work moved.
  The list shows a short object name and the subject of each commit, and leaves out commits that change only the pair's records.
  It reads `none` when no commit is left.
  When git cannot be read, the prompt says so and the fixer still starts.
  The list is read when a fixer is spawned, not on every call.
- A new stencil fragment, `gatefix-fragment-stale-allowlist`, holds the rule.
  Before a fixer changes code a guard flags, it reads the commits that touched the flagged file and the guard's list.
  When a commit moved or renamed an allowed site and kept its behaviour, the fixer updates the entry and leaves the allowed code alone.
  A fixer never changes product behaviour to satisfy a guard.
  When it cannot tell a stale entry from a real fault, it changes neither and names the entry, the code and the two ways to clear it in its reply.
- The fragment is included in the job bodies of the card, darn, Webster verify and Weaver verify fixers.
  The plan and discussion fixers edit no product code and do not include it.
- `internal/fabricengine/beamline.go` and its doc comments now say that `BeamLineCommits` reads any worktree pair's first-parent line, a beam pair being one such pair.
  The card fixer reads the line of a task branch that is not a beam, so the older wording no longer fit.

## Design decisions

- The rule is one shared fragment, so the job bodies cannot drift apart.
- The list of earlier commits goes into the card fixer's prompt only; the other fixers get the rule and read `git log` themselves.
- The prompt carries commit subjects, not diffs: the fixer reads a commit with `git show` when it needs the change.
- Records-only commits are left out of the list because they never move code.

## To check by hand

- No test runs a real fixer against a stale allowlist entry.
  Whether the rule changes a fixer's choice on the failure in #342 is not shown by the tests.
  The tests cover the list's rendering, that it reaches the prompt, and the markers of each stencil.

## Merge danger

**Door:** two-way
**Blast radius:** stencils
