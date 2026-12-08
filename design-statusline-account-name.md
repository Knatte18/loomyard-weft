# Status line names the account as A [1], not account1

`statusline-account-name` · Task · enhancement, claude · starting · Worktree-Create

## What was seen (operator, 2026-12-08)

Claude Code's status line in every session lym launches names the account by its machine directory, such as `account2: [5h: 1%] [7d: 0%]`
(`lym claude statusline`, `internal/claudecli/cli.go`, line built by `RecordStatusLine` in `internal/shuttleengine`).
Nobody names the accounts that way: a hub names them by letter, A and B, and the machine by number, 1 and 2,
and the board already shows them together as `account A [1]`.

## Idea

Print the account as the board does, the hub's letter with the machine number in brackets, then the windows:
`Account A [1]: [5h: 1%] [7d: 88%]`.
Where no hub letter is known, such as a call from outside every hub, print `Account [1]`.
Update the verb's help text and the docs that quote the old line.
