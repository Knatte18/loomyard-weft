## Goal

```markdown
Imported from [issue #461](https://github.com/Knatte18/loomyard/issues/461).

## Problem

A `Plan-Burler-Fix` run halted `failed` (`producer-hard-failure`) because the burler fork audit counted a probe
in a throwaway repository under `.scratch/` as a git write outside every repository the fork created.
The command set `d=.scratch/gitcheck-fix-claims`, ran `git init -q $d` and `git -C $d ... commit`,
and later set `a=$d/.git` and ran `git --git-dir=$a reset --soft HEAD~1`.

## State on main

- `9128f0e55` resolves variables set in the same command, which covers the `git -C $d` calls.
- A call with `--git-dir` or `--work-tree` still counts whatever it names:
  see `parseGitInvocation` and `gitRepositoryOptions` in `internal/burlerengine/cluster.go`.
  So `git --git-dir=$a reset` on a repository the fork created still fails the round.

## What to build

Close the `--git-dir` gap, by one of:

- resolve the path `--git-dir` and `--work-tree` name, and let the call pass when every repository and working tree
  it can reach is one the fork created; an unresolvable path still counts, or
- keep them counting, and state the allowed form (`git -C <dir>`) in the fork prompts
  `contracts/stencils/burler/burler-cluster-fan.md` and `contracts/stencils/burler/burler-fix-self-check.md`
  and in the audit's error.

Provenance: tent-git-shim-broker/loom-halt-2.md
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - push-rules-under-repository-options-omit-git-c (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
