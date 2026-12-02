# Every board view shows a running task account as letter and number

`board-account-always` · Note · enhancement, board, claude

Depends on: [`account-task-account`](design-account-task-account.md)

## Seen (2026-12-02)

`lym board list --text` shows a task's account only as a setting number, such as `account 1 (inherited)`,
and adds `runs on 2` only when the worktree's row differs from it.
A task that runs on the account it inherits shows no account it runs on, and no view shows the hub letter.
A letter's number is the machine's map and can change, so a bare number does not say which account a task uses.
`account-task-account` adds the resolved setting and the latest session's letter, such as `auto → B`, to the README, board.html and `--text`.

## Idea

Every board view shows, for every running task, the account its sessions run on, always, as the letter with the number it maps to on the rendering machine:
`account A [1]`, `account B [2]`.
The setting stays beside it when it differs, such as `auto → B [2]`.
The number comes from the worktree's row, the pick record written at launch: it is the account the running sessions use.
The letter is the one the hub's map gives that number now, not the letter the row recorded,
since a remap while the task runs (A from 1 to 2) leaves the sessions on 1 but makes the recorded letter wrong.
When the row's letter now maps to another number, the view says so, such as `B [1], A at launch, moves to A [2] at next launch`,
and shows `[1]` with no letter when no hub letter maps to 1.
