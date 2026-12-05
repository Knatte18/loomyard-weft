# No shell guard fault: rm -rf and rm -r denies come from user settings

This change carries no code or file difference.
Reading `internal/shellguard` and the Claude engine's deny lists found no rule that treats `rm -rf` differently from `rm -r`.

The reported deny of `rm -rf` on a path under `/tmp` or `~/.cache` came from the user's own Claude Code settings,
a `permissions.deny` entry `Bash(rm -rf /*)` in `~/.claude/settings.json`.
That file lies outside this repository.

The second request, naming the refused part of a compound command, was met earlier by commit `a3b16a709`:
the guard's refusals name the refused part, so the writer can resend the rest.

Closes #397

## Design decisions

- No test was added, because the repository shows no faulty behaviour to reproduce.
- The guard keeps its current rules; a flag-insensitive `rm` rule would add behaviour the guard does not have today.

## To check by hand

- Confirm that `~/.claude/settings.json` holds the `Bash(rm -rf /*)` deny entry and that removing or narrowing it lets `rm -rf` of a `/tmp` path through.
  Nothing here ran that check.
- Confirm that `rm -r` of the same path is allowed by that settings file, which would explain the differing verdicts.
  Nothing here ran that check either.

## Merge danger

**Door:** two-way
**Blast radius:** none
