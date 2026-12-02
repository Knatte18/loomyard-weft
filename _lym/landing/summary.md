# Name Claude accounts by hub letter; every launch uses a numbered one

## What changes

A hub now names its Claude accounts by letter, and each machine maps a letter to its own account number.
The board is shared by every machine of a hub while account numbers differ per machine, so only a machine-independent letter can sit on a board entry.
Every launch runs on a registered numbered account; the login in `~/.claude` is no longer an account lym picks.

- `beam.account` and a board entry's `account` field take `auto` or a hub letter.
  Every validator takes these forms: `beamsetting`, `dobbyengine`, `boardengine`, `boardcli` and `claudeengine`.
  The `dobbyengine` template default of `beam.account` becomes `auto`.
- `claude.account_letters` is a list of single upper-case letters in the hub's default claude config, unset by default.
  A worktree layer that sets it is refused.
  While no list is set, no letter is refused as unlisted, and the hub's letters are every letter from `A` to `Z` whose number the machine registers.
- `claude.account_numbers` is a Machine key that maps a letter to an account number; two letters may map to one number.
  A letter the map leaves out maps to its position in the alphabet, `A` to 1, so an existing `1` and `2` become `A` and `B` with no machine file write.
- A letter written as a letter that a set list lacks is refused wherever a setting or entry names it, naming the list and the command that adds it.
- A hub-wide write of the list is refused while a board entry's `account` field, or the prime's or a beam's `beam.yaml` on this machine, names a letter the list would lack.
  The refusal names each such place (`internal/hubgeom/accountletters.go`).
- Every launch, including one by an engine told no worktree, runs on a registered number with its directory exported.
  An engine told no worktree resolves `auto` over every registered number.
  A directory that resolves to `~/.claude` stays unset in the environment, as `accountEnv.unset` records.
- A launch with no logged-in registered account is refused, naming `lym claude account register` and `lym claude login`.
  A launch on a letter whose number the machine does not register, or whose directory holds no login, is refused naming the same verbs and the `claude.account_numbers` key.
- `lym claude login` and `lym claude account` take a letter, and the chooser shows the letters the hub maps to each number.
- The worktree row's pick record holds the letter and the number it took.
- The glossary's **account** line in `internal/heddleengine/glossary.md` now reads: one login on a machine, its number `<n>` in `~/.claude-account<n>`; a hub and its board name one by a letter, or `auto`.
- `README.md` and `docs/reference/claude-accounts.md` describe the letters.

## Older values

A value an earlier build wrote still loads.
`default` reads as `auto`.
A number from 1 to 26 reads as the letter at that position, `1` as `A`, and counts as listed even while the hub's list lacks it.
Once read as a letter, it resolves through the machine's map like any other letter.
A number above 26 has no letter: it is refused wherever a setting or entry names it, naming the letter list and the command that sets a letter.

## Design decisions

- The letter-to-number map lives in a Machine key, never in the hub's tracked config, because the numbers differ per machine and no reconcile may write a machine file.
- Leaving `claude.account_letters` unset by default keeps an existing hub on `auto` spread over every registered account.
- The resolution lives in `internal/shuttleengine/claudeengine/accountletters.go`.
  Dobby, batten and board reach it through `shuttleengine`'s account capability, as before.
- The list-write check runs from `hubgeom` as a hub-wide check of the claude module, because only it can see the board and the beams' `beam.yaml` files together.
  It reads only values written as letters; `auto`, `default` and legacy numbers do not count.

## Not in this change

`hubreconcile`'s walk that renames legacy numbers to letters in each `beam.yaml` and board entry is not part of this diff.
Until it lands, legacy values keep loading as described above.

## To check by hand

- The test that a list write is refused covers only the comparison of the named letters with the list, not the full path from a `lym config` write to the refusal and its undo (`internal/hubgeom/accountletters.go`, `checkAccountLetterList`).
- A worktree layer that sets `claude.account_letters` to an empty list may slip past the worktree-layer refusal (`refuseWorktreeAccountLetters` in `internal/shuttleengine/claudeengine/accountletters.go`).
  Confirm that `account_letters: []` in a worktree's claude file is refused.

## Merge danger

**Door:** one-way
**Blast radius:** accounts

A letter written to a board entry's `account` field or a `beam.yaml` is read by every binary of the hub's machines.
A build from before this change refuses a lettered account, and a revert of the landing commit does not rewrite the values already written.
The change itself writes no letter; the door closes when an operator sets one, so no machine should run an older build by then.
The blast radius spans the value parser in `beamsetting`, the validators in `dobbyengine` and `boardengine`, the verbs in `boardcli` and `claudecli`, and the launch path in `claudeengine`.
