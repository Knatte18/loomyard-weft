# Resolve same-command shell variables in the burler fork audit

The burler fork audit lets a fork change state in a throwaway repository it created, such as one under `.scratch`.
It failed a whole round when the fork named that repository through a shell variable:
`d=.scratch/x; git init -q .scratch/x && git -C $d commit ...` was counted as a git write outside every repository
the fork created, because the audit read `$d` as a literal path that matched no recorded repository.
The error then told the operator to inspect the target for changes, though the target was never touched.

Closes #446

## What changes

- **Variables set in the same command resolve.**
  A segment made only of `NAME=value` words sets each variable, its value expanded first, so `W=$B/wt` builds on `B`.
  Later words expand `$NAME` and `${NAME}` of a known variable before `cd` and `git -C` paths resolve.
  A `$` inside single quotes or escaped stays literal.
  An unquoted reference to a value holding whitespace or a glob character stays unexpanded.
- **A variable the audit cannot follow is forgotten.**
  That covers a value from `$(...)` or a backquote,
  an assignment the shell may skip or confine to a subshell,
  and any variable a later word may set (a loop, `read`, `export`, a prefix assignment, `+=`, `[`, `printf -v`).
  `eval`, a sourced file and a new `IFS` value forget every variable.
  Variables never carry from one Bash command to the next, since the shell does not keep them.
- **A path that still holds a `$` matches no created repository.**
  This includes a variable the command never set, so `cd $S && git init repo && git -C repo commit` now counts.
- **The error names the directory.**
  A command counted as a write outside every created repository now says where it ran:
  the resolved path, the command's starting directory, a path holding a `$` the audit did not expand,
  a path that climbs above its `~` or `$` anchor,
  or a directory hidden by `--git-dir`, `--work-tree`, a bare `cd` or `cd -`.
- **The fork prompts state the rule.**
  `burler-cluster-fan.md` and `burler-fix-self-check.md` tell each fork to name a throwaway repository
  by its literal path or by a variable the same command set in a plain `NAME=value` segment.
- The shell word splitting and path resolution move from `cluster.go` to a new `shellwords.go`.
  `cluster.go` shrinks enough that its file-length ratchet entry goes.

## Design decisions

- An assignment sets a variable only where the shell surely runs it and keeps it:
  after the start, `;` or a newline, before `;`, a newline, `&&`, `||` or the end,
  outside parentheses, backquotes and backgrounded lists,
  and ahead of any compound command, here-document or new `IFS` value.
  Anywhere else it forgets the variable.
  A compound command is not tracked to its end, which over-forgets after it.
- Forgetting a variable whenever a segment names it bare over-forgets, as when a git argument shares its name.
  In a directory path, a forgotten variable makes the write count.
  In a `git config` key it does not mark later pushes as redirected; see the last item under "To check by hand".

## Tests

`TestFirstMutatingGitCommandScopesToForkRepositories` gains rows for both commands that halted runs,
for `${d}` in double quotes, and for the cases that must still count:
a variable from an earlier command, one set again to an outside directory, one from `$(...)`, one a loop sets,
a single-quoted `$d`, and shapes in which the shell's value of a variable could differ from the audit's.
The row for a relative `-C` under a `cd` into an unset variable now expects the command to count.
`TestAuditClusterRound` pins the directory in the error for the starting directory and for an unset variable.
The existing push-after-`ln` row now reports the expanded push source `/wt/.scratch/exp2/r` instead of `$S/r`.

## To check by hand

The audit models the shell lexically, so each of these is a way it could pass a write it should count.
The diff handles each as described; check that the handling is complete.

- A skipped or confined assignment could set a variable:
  one after `&&` or `||`, in a pipeline, in a backgrounded list, a subshell, `$(...)` or a loop body.
  See `shellVariables.apply` and `splitShellSegments` in `internal/burlerengine/shellwords.go`.
- A path with an unexpanded `$` could match a created repository, as in `git -C $d/$e` where `$e` climbs out.
  See `rootContaining` and `record` in `internal/burlerengine/cluster.go`,
  and `resolveShellPath` in `internal/burlerengine/shellwords.go`.
- An unquoted expansion the shell splits or globs could be read as one directory,
  as in `d='/tmp/r/x -C /srv/target'; git -C $d commit`.
  See `shellVariables.expand` in `internal/burlerengine/shellwords.go`.
- A config key held in a variable the audit has not expanded escapes the push-redirect check.
  `namesPushRedirectKey` in `internal/burlerengine/cluster.go` matches literal prefixes only,
  so `git config $k /srv/target` followed by `git push` could pass where `$k` is `remote.o.url` and was forgotten.
  This follows from reading the code; no such command was run through the audit, and this change does not fix it.

## Merge danger

**Door:** two-way
**Blast radius:** burler
