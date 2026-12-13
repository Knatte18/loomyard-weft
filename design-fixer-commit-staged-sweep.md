# Burler fixer per-finding commit sweeps in files an earlier finding left staged by git rm

`fixer-commit-staged-sweep` · Note · bug, burler

Imported from [issue #448](https://github.com/Knatte18/loomyard/issues/448).

## What happened

A burler code fixer (round 1) commits once per finding.
The friction note:

> Files removed with `git rm` for one finding stayed staged, and the next finding's `git add <paths> && git commit` swept them into its commit.
> The commit does not build alone and cannot be rewritten here.
> The per-finding commit rule would have held with a `git diff --cached --stat` check before each commit, or with `rm` in place of `git rm`.

## Why it is abnormal

The branch now holds a commit that mixes two findings and does not build on its own.
Amending is refused in lym sessions, so the fixer cannot repair it.

## What to do

In the fixer's commit instructions, require a `git diff --cached --stat` check before each per-finding commit, or a pathspec commit (`git commit -- <paths>`) that leaves unrelated staged entries out.

Provenance: remove-closed-area/burler-code-r1.md
