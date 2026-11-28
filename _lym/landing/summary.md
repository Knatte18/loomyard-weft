# burler: name the broken fork-audit rule and state a halt's way forward

A review fork that ran `ln` and then pushed from its own throwaway repository halted the run.
The error said the fork ran git "outside a repository it created", which was not the rule it broke,
and a review-round halt named no way forward.
The fork briefs also forbade every state-changing git command, while the audit allowed some in throwaway repositories.

Closes #296

## What changes

- A git-mutating violation names the rule that the command's first counted invocation broke,
  such as "a push after ln, since a link may lead out of every repository the fork created".
- A fork-rule violation in a review round now ends with a way forward, as one in a fixer's self-check already did.
- When a fork may have changed the target, the way forward says to inspect and undo changes
  to the working tree, HEAD, branches, tags and remotes, not the working tree alone.
- When the audit finds no target change, the message says what it checked:
  no write or edit call, and no state-changing git command outside a repository a fork created.
- `burler-cluster-fan.md` and `burler-fix-self-check.md` now state the throwaway-repository allowance and its limits,
  including what makes every later push a violation.
- The `burlerengine` package doc now states the narrowed file and git bans, the `include.` and `includeif.` config keys,
  that a push fails after `ln` or after a `git remote` change in an unresolvable directory,
  and the new error and way-forward wording.

## Design decisions

- **Which commands count is meant to be unchanged.**
  `cluster.go` replaces the audit's yes/no result with the broken rule's name, where `""` means no violation.
  A push after `ln` still counts.
- **The first call that can redirect a push names the rule.**
  A later `ln` after a redirecting config key does not replace the config-key rule.
- **A violation still halts the run, even when the audit finds no target change.**
  The issue asks to consider rerunning such a round without a `failed` halt; this change does not do that.
- **The briefs are stricter than the audit about files.**
  They forbid shell writes outside a throwaway repository,
  while the audit's checks cover write and edit tool calls and git commands.

## To check by hand

- The file-write ban in `burler-cluster-fan.md` and `burler-fix-self-check.md`
  reaches every file outside a throwaway repository the fork created.
  Confirm that this is intended, including for `mkdir` and `ln` in a scratch directory around such a repository.
- The same two briefs allow `git worktree add` to create a throwaway repository only when run from a throwaway repository.
  Confirm that this limit is intended.
- No live review round was run with the new briefs.

## Merge danger

**Door:** two-way
**Blast radius:** burler
