# weaver: merge the parent for a missing baseline, name the failed step

Weave stopped for a person in two cases where it could act or say more.

A branch can lack the parent commit that set a test package's cost baseline, and the run waited for someone to merge it.
The batch gate now merges the parent itself when its only failures are budget findings,
some of them against such baselines, and runs again on the merged tree.
The plan-level verify already did this.

- The batch prompt tells the session to leave that merge to Weaver and to treat such a call as passed when nothing else fails.
- A report that is not `OK` over a gate that passes after the merge gets a re-prompt to finish and rewrite it.
- When the merge conflicts or is refused, or the rerun still lacks a baseline and nothing else fails,
  the run stops for the parent instead of starting another attempt on the next model.

A plan-level verify that failed without a failing test gave a stop reason that named no cause, after spending its verify fixers.

- The stop reason now names the failed runs with the start of their findings, or the error the gate call ended on.
  When neither can be read, it quotes the end of the log.
- No verify fixer starts for a rerun that no source edit can fix:
  a shell that cannot start, a gate call refused before any run failed (other than a refused scope),
  or runs that failed only on a machine resource shortage with no failing test named.

`internal/landingshed` and `internal/weaverengine` now share `verifytree.FindEndedCall` to read a call that ended on its own error.

Closes #545
Closes #543

## To check by hand

- The `head_sha` of a report rewritten after the merge, in `reportAfterMerge` (`internal/weaverengine/strand.go`).
  The session is told to keep it when it committed nothing since writing the report, so that it is not the merge commit.
  A commit it makes on top of the merge still counts the parent's changes as the batch's own.
- A verify whose log names a failing test and also carries a resource shortage label goes to a fixer,
  in `unfixableCause` (`internal/weaverengine/failedstep.go`).
  No test covers that case.
- A batch gate merge that moves the tree and stays short of a baseline stops for the parent,
  in `batchGateClosure` and `classifyAttempt` (`internal/weaverengine/strand.go`).
  No test covers that case for the batch gate.

## Merge danger

**Door:** two-way
**Blast radius:** weaver
