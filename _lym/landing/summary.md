# Refuse beam ready, describe and merge-parent where the landing cannot go

Three beam landing verbs skipped guards their siblings apply.

`lym beam ready`, `lym beam describe` and `lym beam merge-parent` judged only the entry: an open beam with its marked pair on this machine.
None checked who owns the beam.
On a machine that kept its local pair after a hand-over, `ready` wrote and committed a final ready record for a beam the other machine owns.
`describe` stamped the landing record there, and `merge-parent` filed a task into a beam owned elsewhere.
All three now refuse a beam another machine owns, or whose parent another machine owns, naming `lym adopt`, as `lym beam land` and the pull request verbs do.
`ready` refuses such a beam whether or not it is already flagged.

`merge-parent` also ran after `lym beam ready`.
A member filed after the flag never starts, and the beam's landing is refused while an open entry has the beam as its parent.
So the beam stuck until someone cancelled the merge task.
`merge-parent` now refuses a beam whose ready record stands, and a beam whose pawl run is absent or not at Beam-Await, naming `lym batten status`.

## Design decisions

- Two shared judges in `internal/beamcli/land.go` replace the per-verb sequences.
  `judgeBeamHere` reads the machine and the board's owners, then runs the entry and owner checks; `ready` uses it.
  `judgeAwaitingBeam` adds the Beam-Await and not-ready checks on top.
  The pull request verbs, `describe`, the describer's rewrite after a member landing and `merge-parent` use it.
  It replaces `judgePullRequestVerb` and `judgeDescribable`, whose bodies it now holds.
- `land` keeps its own order, with the run check between the entry and owner checks, since its tests pin that refusal order.

## Tests

Each verb's table gains a row for a beam owned by another machine.
`TestMergeParent` gains rows for a flagged beam and for a run at Finalize.
Its filing rows now start from an unflagged beam at Beam-Await, as the verb now requires.
On the merge base each new row fails: the verb writes the record, stamps the description or files the task instead of refusing.

## Merge danger

**Door:** two-way
**Blast radius:** beamcli
