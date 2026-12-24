# Refuse a draft on a board entry whose run has started

Setting a task back to `draft` could answer `{"ok":true}` while its run was already starting.
The board held no run status yet, and the run then wrote its own status over the draft and went on.

A batten start now claims its board entry with `starting · Worktree-Create` as it seeds the run's status,
before it makes a worktree.
A task set to `draft` before that claim stays a draft: the start gives way with no run status and no pair,
and names the release and `lym batten run <slug>`.

After the claim, setting the entry to `draft` is refused, whether by `lym board set-status`, an upsert or a merge.
The refusal is a `*boardengine.RunDraftError`, which matches `ErrRunLocked`,
and names `lym tender pause <slug> --hold` and `lym batten cancel <slug>`.
For a done entry whose run has not ended, it says to let the run finish instead.

## Design decisions

- A run status on the entry is not the only sign of a run.
  Through the new `Config.RunUnfinished` seam, `internal/hubboard` also reads the run's status file in the prime worktree,
  so a cleared or replaced status does not lift the refusal.
  A status file that does not read counts as a run.
- That file is read without the status lock: a run holds that lock while it takes the board's write lock.
- `Board.SetStatus` and the run-status writes are exempt, so a cancel can still leave its entry a draft.
  A new caller that writes a status for a user must use another board method.
- The claim at start, `Board.ClaimRunStart`, writes the local board only.
  The Worktree-Create row claims again after pulling the board, and refuses the row if the pulled entry is a draft.
  A status write at that row, such as a halt, also leaves a draft task a draft.

## Not run

`TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` in `cmd/lym`, whose ratchet entry for
`internal/battencli/arm.go` this change lowers, has not been run.
Run it with `go test ./cmd/lym -run '^TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet$'`.

## Merge danger

**Door:** two-way
**Blast radius:** board
