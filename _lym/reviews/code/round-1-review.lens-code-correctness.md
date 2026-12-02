```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: I traced each function and branch the diff adds or changes, with concrete inputs and the failure of each call it makes.

**Per function or branch: the case I ran, and whether it is correct**

- `ListedAccount.Cell`:
  - `{Unread: true}` gives `not read`. Correct.
  - `{Number: 3}` gives `[3]`. Correct.
  - `{Number: 1, Letter: "A"}` gives `A [1]`. Correct.
  - The zero value gives `[0]`. This cannot happen in practice, because only a row that passes `usable()` reaches it, and that needs a number that parses.
- `ListedAccount.Text`: every case prefixes `account `, so `account not read` and `account A [1]` both come out right. Correct.
- `boardView.accountCell`:
  - The slug is missing from the modes, or the modes are nil: `""`. Correct.
  - `Unread`: `cellText("not read")`. Correct.
  - A read account: `codeSpan("A [1]")`. Correct.
- `boardView.accountText`: found gives `Cell()`, and not found gives `""`. Correct.
- `hubgeom.ListedAccounts`:
  - nil slugs give an empty map and nil failures. Correct.
  - When `heldAccountOf` errors, the slug is marked `Unread` and the error is joined with its slug. Correct.
  - When there is no worktree or no row, the slug is left out of the map. Correct.
  - When `Letters` is empty, the account has only a number. Correct.
  - When `Letters` is `[A C]`, `Letter` is `A`, the first alphabetically, which matches the letter `hubCandidates` gives an `auto` pick. Correct.
- `readEntryAccounts`:
  - The board does not read: it warns and returns nil, so no task shows an account. Correct.
  - Notes, projects and done tasks are filtered out, and only open tasks are passed on. Correct.
- `listedAccountCells`:
  - The listing holds the root, a note and tasks: only the task slugs are read. Correct.
  - `PrimeWithoutGit` fails: every task is marked `not read` and nothing else. Correct.
- `Claude.HeldAccount`:
  - No worktree name or `AccountDir`: `false`, nil. Correct.
  - A row that is not usable counts as none. Correct.
  - When `lettersNow` errors, it returns `false` and the error, and the caller marks the task `Unread`. Correct as written, but see finding 2.
- `Claude.lettersNow`:
  - Hub list `[A, B, C]` with no machine map, row number 2: `hubLetters` sorts the list to `[A B C]`, and `lettersOf(2)` gives `[B]`. Correct.
  - Hub list `[A, B]` with number 9: nil. Correct.
  - Hub list `[]`: `newLetterMap` reads an empty list as `listed == nil`, so the registry path is taken. This is consistent with the pick's own reading.
  - No hub list and the registry is absent: it calls `registeredNumbers`, which seeds and writes the registry (`accountregistry.go:84-89`). See finding 1.
  - No hub list and the registry is corrupt, or the home directory does not resolve: it errors. See finding 2.
  - The engine was told no config directories: it gets an empty `letterMap`, so `listed` is nil and it reads the registry. This path is unreachable, because `HeldAccount` returns early when there is no `AccountDir`.

**Findings**

1. **LOW, design.** `internal/shuttleengine/claudeengine/accountletters.go:117-128`, together with `internal/shuttleengine/accountkeeper.go:16`.
   - `HeldAccount` is now a read path that can write: with no hub list and no registry file, `lettersNow` → `registeredAccounts` → `registeredNumbers` seeds the machine's account registry through `updateRegistry`.
   - That makes every board render (`BeamModes` → `readEntryAccounts`) and every `list --text` a possible writer of machine-wide state under the registry lock.
   - The interface comment was reworded from "without writing" to "without writing it" to make room for this.
   - The write is consistent, because it is locked and idempotent, but a read-only display contract now has a side effect.
   - Evidence: `accountregistry.go:81-89` and diff `005` line 9.
2. **LOW, design.** `internal/shuttleengine/claudeengine/accountkeeper.go:58-61`.
   - When the letter lookup fails, the whole held account fails, so a task whose row read cleanly shows `account not read` instead of `[n]`.
   - This happens when `claude.yaml` fails to load, or, with no hub list, when the registry is corrupt or the home directory does not resolve.
   - One machine-wide registry or config fault blanks the account of every running task on the board, though every number was readable.
   - The summary states "A failed row read still shows `not read`", but this is a failed letter read, not a failed row read.
   - Evidence: diff `006` lines 21-24 and `accountletters.go:118-127`.

No other wrong result, swallowed error or inconsistent failure state turned up.

**Tool calls**

- 1: I read `accountRow.usable` and `accountRow.number` in `accountrow.go`, and `cellText` and `codeSpan` in `render.go`, to run the zero and unparsable number cases and the cell formatting. My context held only their call sites.

No throwaway repository was created.
