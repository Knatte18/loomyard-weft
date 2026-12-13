# Resolve same-command shell variables in the burler fork audit

The burler fork audit lets a fork change state in a throwaway repository it created, such as one under `.scratch`.
It failed a whole round when the fork named that repository through a shell variable:
`d=.scratch/x; git init -q .scratch/x && git -C $d commit ...` was counted as a git write outside every repository the fork created,
because the audit read `$d` as a literal path that matched no recorded repository.
The error then told the operator to inspect the target for changes, though the target was never touched.

## What changes

- **Variables set in the same command resolve.**
  A segment made only of `NAME=value` words sets each variable, its value expanded first, so `W=$B/wt` builds on `B`.
  Later words expand `$NAME` and `${NAME}` of a known variable before `cd` and `git -C` paths resolve.
  A `$` inside single quotes or escaped stays literal.
- **A variable the audit cannot follow is forgotten.**
  A value from `$(...)` or a backquote, and any variable a segment names bare or in a `NAME=` word otherwise
  (a loop, `read`, `export`, a prefix assignment), stays unexpanded, so its directory matches no created repository and the write still counts.
  Variables never carry from one Bash command to the next, since the shell does not keep them.
- **The error names the directory.**
  A command counted as a write outside every created repository now says where it ran:
  the resolved path, the command's starting directory, a path through a variable the audit cannot resolve,
  or a directory hidden by `--git-dir`, `--work-tree`, a bare `cd` or `cd -`.
- **The fork prompts state the rule.**
  `burler-cluster-fan.md` and `burler-fix-self-check.md` tell each fork to name a throwaway repository by its literal path
  or by a variable the same command set in a plain `NAME=value` segment.
- The shell word splitting and path resolution move from `cluster.go` to a new `shellwords.go`.
  `cluster.go` drops from 1005 to 916 lines, so its file-length ratchet entry goes.

## Design decisions

- Expansion is lexical and in segment order, like the existing `cd` handling: a conditional assignment such as `a && d=x || d=y` takes the last one written.
  The audit already reads `cd a || cd b` the same way.
- Forgetting a variable whenever a segment names it bare over-forgets, as when a git argument shares its name.
  That errs toward counting a write, never toward passing one.

## Tests

`TestFirstMutatingGitCommandScopesToForkRepositories` gains rows for both commands that halted runs,
for `${d}` in double quotes, and for the cases that must still count:
a variable from an earlier command, one set again to an outside directory, one from `$(...)`, one a loop sets, and a single-quoted `$d`.
`TestAuditClusterRound` pins the directory in the error for the starting directory and for an unset variable.
The existing push-after-`ln` row now reports the expanded push source `/wt/.scratch/exp2/r` instead of `$S/r`.

## Merge danger

**Door:** two-way
**Blast radius:** burler
