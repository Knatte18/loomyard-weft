# Edit-loop notice fires on Code-Burler-Fix runs that go on

`edit-loop-notice-fires-on-fixers` · Note · bug, shuttle

## Seen

On 2026-12-11 between 13:00 and 13:30 UTC, the edit-loop watch (`internal/shuttleengine/editloop.go`) posted its notice for three runs:
shuttle-run-record-stale-save (`relaunch.go`), autonomy-mailbox-head-blocks (`mailbox.go`) and running-project-body-uneditable (`replay.go`).
Each named the `code-burler-fix` agent, and each run went on to its gate and its next row without a loop.

## Idea

Find what makes a fixer return a file to earlier content three times without looping,
such as several lens fixers editing one file, or an edit undone after a failed verify,
and keep the watch from counting it, or raise its threshold for fix rows.
