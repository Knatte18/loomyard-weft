# Name the failure in the Code-Burler-Fix gate halt reason

When the fixer's gate stops on a failure that no fix or review round mends, the run halts at the fix row.
If the gate had first merged the parent branch, the halt reason held only the note about that merge and a log path.
The log goes with the worktree, so nothing that outlives it said what had failed.

The reason now carries everything the gate says ahead of its log path:
the merge note when there is one, then the failure, the packages or runs at fault, and the way forward.
The quoted log after the path is still left out.

Closes #550
Closes #551

## Design decisions

- `terminalGateStop` in `internal/shedadapters` cuts the gate's text at its `Full log:` line instead of at the first blank line.
  A note the gate puts ahead of the failure can then no longer hide it.
- The same cut also corrects what a resume does.
  A stop on test packages over budget is recognised by its wording, which the merge note used to hide.
  The fixer's report was then archived and the fixer ran again.
  Such a stop now keeps the finished round when its fixer report passes the check, and a resume hands it to judgment,
  as already happened without a merge.
- The case is a new row in the existing table test of the fix row's gate failures.

## Merge danger

**Door:** two-way
**Blast radius:** shedadapters
