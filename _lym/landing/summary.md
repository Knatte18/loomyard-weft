# Refuse positional words on `lym reed attach`

`lym reed attach` now refuses any positional word with an `unknown command` error and exit code 1,
before it boots a session or hands the terminal to tmux.
Until now the word was ignored, so `lym reed attach help` and `lym reed attach -- --help` attached.

The reported bug, that `lym reed attach --help` boots the session, does not reproduce: that form prints the help.
The `area-trial-lyt` research report is corrected to say so,
and names the operator's own client as the most likely source of the attach it saw.
Its preamble and index entry record the new refusal.

## Design notes

- The check is `cobra.NoArgs` on the verb, so `--help` still prints help.
- Positional words added to the `lym a` or `lym s` shortcuts reach `reed attach` and are refused there too.
  `lym s` runs its earlier steps, `adopt --here --no-orch` and `beam start`, before that refusal.
- `TestExitCode_UnknownModule` gains a row for `reed attach -- --help`.
  Its rows now run in a temporary directory, so an attach that accepted the word would reach no session.

## To check by hand

- `tools/sandbox/SANDBOX-WEBSTER-SUITE.md`, scenario W1, passed a word to `lym reed attach`, which is now refused.
  It now says to run `lym reed attach` from the run's worktree.
  The scenario was not run.

## Merge danger

**Door:** two-way
**Blast radius:** reed
