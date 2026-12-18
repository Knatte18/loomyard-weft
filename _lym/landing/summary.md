# Read a here-document body as data in the fork git audit

The review fork audit in `burlerengine` fails a round when a fork's Bash command runs a git command that may change a repository the fork did not create.
Its shell splitter read every line of a command as commands, a here-document's body included.
A fork that fed example command strings to a `grep` loop through `done <<'LIST'` therefore failed the round with a git-mutating finding:
a `git mv` line in the body counted as a `git mv` the fork ran, although the script ran no git command.
The finding's way forward then asked for an inspection and undo of changes that never happened.

Now a here-document's body yields no segment and is never read for git invocations.
The exception is a body whose opening line holds a command that may run it as shell code; such a body is still read as commands, as before.

Closes #484

## Design decisions

- A line feeds its here-document bodies to shell code when any of its words names a shell (`sh`, `bash`, `dash`, `zsh`, `ksh`, `mksh`, `ash`, `busybox`), `eval`, `source` or `.`, bare or behind a directory path.
  A line whose command name holds a `$` or a backquote counts too, since `$SHELL <<E` may run its body.
  The check looks at every word of the line, not only at the command the here-document is attached to, so `cat <<E | sh` keeps its body read as commands.
  This errs toward reading a body: a false match falls back to the old behaviour, never to a missed git command.
- Quoted and unquoted delimiters are treated alike.
  An unquoted body still undergoes command substitution, but the audit does not read `$(...)` or backquotes as git invocations on an ordinary command line either.
- A body ends at its line equal to the delimiter, leading tabs ignored under `<<-`; several here-documents on one line are read in order, and a body with no end line runs to the end of the command, as the shell reads it.
- A `<<` inside `(( ))` is an arithmetic shift and opens no here-document, so `$((1 << 2))` hides none of the lines after it.
- A here-document still ends the run of segments whose assignments the audit keeps, as before.

## Tests

`TestFirstMutatingGitCommand` gains rows for the reported loop, an unquoted body holding an apostrophe, a `<<-` body, two bodies on one line, a git call after a body's end line, bodies fed to `bash`, to `/bin/sh` through a pipe and to `$SHELL`, and an arithmetic shift.

## Merge danger

**Door:** two-way
**Blast radius:** burlerengine
