# Check for a dirty tree first and tell fixers the comment lint verb

Closes #383
Closes #384

## What changes

A fixer could not see what the comment lint judges, and the gate reported lint findings the worktree had already fixed.
Both cost attempts that no test had judged.

- `loomshed.NewVerifyGate` checks the worktree for uncommitted and untracked paths before the comment and headroom lints.
  The lints read only commits, so a fix left uncommitted used to sit behind a finding it had already fixed.
  A dirty worktree now fails the arrival with the dirty paths, and the message says no lint and no verify command ran.
- A comment lint finding from that gate closes with the `lym loom lint-comments --base <base>` call that checks a fix from the gate's own base.
- `lym gate test --gate <key>` lints comments from the same base as that gate:
  the merge base with the parent tip the run's merge record names, else with the pair's parent branch.
  It so reads the branch's committed comments too, and its failure report names the `lym loom lint-comments --base` call, in the cut line as well.
  Outside a hub, or with no parent branch, it lints from HEAD.
  A base that cannot be read prints a line saying only the changes since HEAD were linted.
  A key whose `lints` name no `comments` prints a line saying the call checked none, with the command that does.
  `pattern` and `tiers` still lint from HEAD.
- The cold fixer prompt (`gatefix-frame-cold`) gains a time budget marker, `time_budget`, filled from `gatefixer.PromptInputs.Timeout`,
  and a section on comment line findings that names `lym loom lint-comments` and the report's `--base`.
  Each fixer caller passes its own timeout: the gate fixer, the card fixer, and the weaver and webster verify fixers.
  A zero timeout renders as "not set".
- The darn and verify fixer bodies tell the fixer to commit each fix its first re-run accepts before it runs a wider gate,
  because the gate judges only the committed tree.
  A failure the wider gate reports outside the report's list, not caused by the fixer's own edits, is named in the reply and not chased.
- The writer prompts of gated rows (`darn-fragment-make-change`, `darn-fragment-make-change-gated`) and the burler fix scope rules
  name `lym loom lint-comments --base <the merge base of HEAD with the parent tip>` to run before each commit.

## Design decisions

- The dirty check runs ahead of both lints, rather than naming dirty paths beside the findings, so a fixed-but-uncommitted state is never reported as a lint failure.
- The merge record's tip is preferred to the local parent branch as the base, because the local branch can lag a tip the task merged.
  The intent is that `lym gate test` and the verify gate lint from the same base; the diff does not touch how the verify gate reads its own.
- A fixer outside the report's list is told to stop rather than fix within a bound, so a failing unrelated test cannot use up its time budget.

## Not done

A comment-lint-only rejection still counts against the gate's attempt budget.

## To check by hand

Read the rendered prompt text, which no test asserts:
- the commit-first and not-chasing bullets in `gatefix-body-darn.md` and `webster-body-verify-fix.md`;
- the `lym loom lint-comments` lines in `darn-fragment-make-change.md`, `darn-fragment-make-change-gated.md` and the burler fix scope rules;
- the new `lym gate test --gate` stderr lines, which only the stdout of one fixture covers.

## Merge danger

**Door:** two-way
**Blast radius:** gate
