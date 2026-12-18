# Read here-document bodies as data in the git-mutation audit

The Bash audit in `internal/burlerengine` read every line of a here-document as a command.
A test loop that fed example strings such as `git mv app/s /r/_lym/s` through `<<'LIST'` was reported as a git mutation,
although it ran no git command.
The audit now reads a here-document body as data when nothing shows the shell may run it.

Closes #484

## Design

The audit reads all bodies of a command as commands, as before, in these cases:

- A word outside the bodies names a shell-code runner, such as `sh`, `eval`, `source` or `ssh`, bare or behind a path.
  The whole command is checked, not only the opening line,
  because a loop, a subshell or a continued pipe can feed a body to a shell from another line.
- A command name holds a `$` or backquote the audit cannot read.
  Behind a wrapper such as `sudo` or `env`, every word counts as a possible command name.
  Other arguments do not count, so `"$c"` in the reported loop leaves its body as data.
- `sudo` or `doas` has an option that may start a shell, or output goes to a `>( )` process.
- A body with an unquoted delimiter holds a `$(` or a backquote.
- A body has no end line, or has a line that opens with the delimiter and a `)`.
  Either can mean that the audit's idea of where the body ends differs from the shell's.

The shift in `(( ))` opens no here-document.

Known limits, where a body that runs is read as data:

- Only the names in `shellCodeRunners` are recognised as runners.
  Another command that runs its input as shell code, such as `at now <<E`, leaves its body unread.
- A body written to a script that the same command then runs by its path is unread,
  because no word in the command names a shell.

## To check by hand

Check by reading that each of these rules in `internal/burlerengine/shellwords.go` is wide enough:

- Where a body ends (`endOfHereDocumentBodies`):
  a delimiter the audit reads differently from the shell can hide the rest of the command.
- Which unquoted bodies run a command substitution (`endOfHereDocumentBodies`):
  the test is a `$(` or a backquote in the body.
- Which commands may run a body (`shellCodeRunners`, `mayRunShellCode`):
  the test is a fixed list of names, unreadable command names and the `sudo` or `doas` options.

## Merge danger

**Door:** two-way
**Blast radius:** burlerengine
