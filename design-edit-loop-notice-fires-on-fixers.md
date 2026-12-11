# Edit-loop notice fires on Code-Burler-Fix runs that go on

`edit-loop-notice-fires-on-fixers` · Task · bug, shuttle · starting · Worktree-Create

## Seen

On 2026-12-11 between 13:00 and 13:40 UTC, the edit-loop watch (`internal/shuttleengine/editloop.go`) posted its notice for four runs:
shuttle-run-record-stale-save (`relaunch.go`), autonomy-mailbox-head-blocks (`mailbox.go`),
running-project-body-uneditable (`replay.go`) and dag-batcher-run-stops (`targetdirs.go`).
Each named the `code-burler-fix` agent, and each of the first three runs went on to its gate and its next row without a loop.

## Idea

Find what makes a fixer return a file to earlier content three times without looping,
such as several lens fixers editing one file, or an edit undone after a failed verify,
and keep the watch from counting it, or raise its threshold for fix rows.
