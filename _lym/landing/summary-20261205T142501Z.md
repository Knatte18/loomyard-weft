# No change: the rm -rf refusal comes from Claude Code's permission rules

The report said the shell guard refused a whole Bash command that held `rm -rf` of a path under `/tmp` or `~/.cache`,
and allowed `rm -r` of the same path.
It asked for both forms to be judged alike and for the refusal to name the refused part.
This change makes no edit: neither request points at a fault in this repository.

## Findings

- The guard table in `internal/shellguard` has no row that refuses `rm -rf`.
  Its one `rm` row, `computedRmPattern`, refuses an `rm` whose arguments hold a variable expansion or a command substitution.
  It reads the arguments only for an expansion, so `-rf` and `-r` get the same verdict.
  The Claude-specific denies in `internal/shuttleengine/claudeengine` hold no `rm` rule either.
- The refusal came from the Claude Code user settings on the machine that ran the session.
  Its `permissions.deny` list holds rules such as `Bash(rm -rf /*)`, `Bash(rm -rf ~/)` and `Bash(rm -rf /home)`.
  Claude Code reads the `*` as a wildcard, so `rm -rf /tmp/x` matches and `rm -r /tmp/x` does not.
  Claude Code also refuses a compound command whole when one of its subcommands matches a deny rule.
  That settings file lies outside this repository, and no code here writes it.
- Every steer of the guard table already opens with `wholeCommandRefusal`,
  which says nothing in the command ran and names the refused part.
  That clause landed in `a3b16a709`, before the session that reported the refusal.

## Design decisions

- No test is added: no code here produces the reported refusal, so a test that fails before a fix cannot reach it.
- The fix belongs to the machine's Claude Code settings:
  narrowing or removing the wildcard `Bash(rm -rf /*)` deny rule makes `rm -rf` of a `/tmp` path pass as `rm -r` does.

## Merge danger

**Door:** two-way
**Blast radius:** none
