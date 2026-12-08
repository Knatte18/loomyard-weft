# claude statusline: name the account by hub letter and number

Claude Code's status line named an account by its machine directory, such as `account2: [5h: 1%] [7d: 0%]`.
The board already names accounts by the hub's letter with the machine number in brackets, such as `account A [1]`,
and the status line now does the same: `Account A [1]: [5h: 1%] [7d: 88%]`.

## What changes

- `RecordStatusLine` in `internal/shuttleengine/claudeengine` builds the label from the hub's letter map,
  the same one the account overview and `lym claude account show` use.
  The label is the hub letters that map to the account's number, then the number in brackets.
- Outside every hub there is no letter map, so the label is the number alone: `Account [1]`.
  A hub where no letter maps to the number shows the same.
- A legacy `default` session still shows `default`.
- The verb's help text, the package doc and `docs/reference/claude-accounts.md` quote the new line.

## Design decisions

- The letters come from the hub's letter map when the status line runs, not from a flag on the launch's status line command.
  The command and its cached form stay unchanged, so sessions already running pick up the new label at their next refresh,
  and the operator's own sessions, which launch by number with no letter, get it too.
- When several hub letters map to one number, the label lists them all, as `Account B, C [2]`.
  This matches how the account overview names such an account.

## Tests

`TestClaude_RecordStatusLine` pins the new label.
It adds rows for two letters mapping to one number and for a call from outside every hub.
The session ledger and cached status line tests take the new label.

## Merge danger

**Door:** two-way
**Blast radius:** claudeengine
