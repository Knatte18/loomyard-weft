# Say whose step a raw git push in a way forward is

Several refusals and notices told their reader to run a raw `git push`.
The shell guard refuses that command in every agent session but the orch's, so any other agent that followed the text was stopped.

Each of these texts now says, right after the command, that the push is the orch's or the operator's step, and that any other agent session asks the orch to run it.
The commands themselves are the same, and the guard is not loosened.

The texts are:

- the push of the prime's code branch, after a failed push, a diverged branch or a held-back landing
- the restore of commits that origin's rewind of a task branch dropped
- the delete of refs that a clone's unanswered seed push may have left on origin
- the hand push of an archive tag after a failed remote teardown
- the archive and delete of a leftover records branch when a landing run re-makes its pair
- the delete of a leftover branch that stops `lym fabric add`, and of an unlanded branch on origin
- the move of plain archive tags that `lym fabric cleanup --remote` lists

## Design decisions

- No text swaps the raw push for a verb, since none was found that does the same step.
  `lym fabric push` pushes only the records side in the prime, and holds back a branch that origin rewound.
- Every text carries the clause, also those that mostly reach the orch.
  The same text is stored in failed-push records and run statuses, which other sessions read.
- The clause is one constant, `fabriclayout.RawPushOwner`.
  `runpusher` now takes the prime's push step from `fabriccore.PushStep` instead of its own copy.
- `pattern/PATTERN-refusal-way-forward.md` records the rule for fabric and batten.
  It is held by review, since the scan for denied commands does not cover those modules.

## Not covered by a test

No test asserts the new clause in the texts of `internal/fabricengine` (`remoteleftover.go`, `cleanupremotewarp.go` and `destroy.go`), or the step `internal/runpusher/parentseams.go` passes on.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
