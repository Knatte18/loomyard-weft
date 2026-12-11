# Check ownership and ready state before beam landing verbs act

`lym beam ready`, `describe` and `merge-parent` did not check which machine owns the beam.
On a machine that kept its local pair after a hand-over, `ready` could commit a final ready record,
`describe` could stamp the landing record, and `merge-parent` could file a task,
all for a beam another machine owned.
All three now refuse a beam that another machine owns, or whose parent another machine owns, naming `lym adopt`.

`merge-parent` also accepted a beam already flagged ready.
The merge task it filed never started, and its open entry held the beam's landing until someone cancelled it.
It now refuses a flagged beam, and a beam with no pawl run or whose run is not at Beam-Await.
A halted run at Beam-Await still passes.

## Design decisions

- `judgeBeamHere` in `internal/beamcli/land.go` holds the entry and owner checks.
  `judgeAwaitingBeam` adds the Beam-Await and not-flagged checks.
- `describe`, `merge-parent` and the `pr` verbs that used `judgePullRequestVerb` now share `judgeAwaitingBeam`,
  which replaces that function and `judgeDescribable`.
  The `pr` verbs run the same checks in the same order as before.
- `ready` runs `judgeBeamHere` before it reads the ready record, so ownership is checked on a flagged beam too.
  A non-owner machine therefore no longer gets the "already flagged" report,
  and no longer commits a ready record that a failed commit left behind.

The `beam` help texts, the package documentation and the `bug-hunt-sessions` research outcome are updated to match.

## Merge danger

**Door:** two-way
**Blast radius:** beam
