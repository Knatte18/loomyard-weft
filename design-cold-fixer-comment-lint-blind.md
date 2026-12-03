# Verify gate comment lint: dirty-tree check first, fixer told the lint verb

`cold-fixer-comment-lint-blind` · Task · bug, loom, lint, gate · draft

Depends on: [`gate-findings-name-farm-host`](design-gate-findings-name-farm-host.md)

Bundles two findings in loom's verify gate and its cold fixer around the comment lint: the fixer cannot see what the gate lints, and the gate reports a lint finding the worktree already fixed.

## Seen: the cold fixer is blind to the comment lint (issue #384)

In a Darn-Write run, the gate's comment lint rejected rounds that no test had judged, and each rejection counted toward the gate's attempts.

- The first arrival found 53 comment line findings.
- The cold fixer fixed them and replied that `lym gate test --gate darn-write` passed with exit 0.
- The next arrival still failed with one finding: `internal/farmlisten/dependencies.go:2: line length` (`attempt=2 count=1`).
- Later a newly committed comment drew another single finding (`attempt=7 count=1`), in the last of the three chair attempts, and the run halted `blocked`.

`lym loom lint-comments --base <commit>` checks exactly this, uncommitted edits included, but neither cold fixer transcript mentions it.
A fixer's passing `lym gate test --gate darn-write` did not show that loom's gate would accept the comments.

## Seen: a halt on a lint finding fixed but not committed (issue #383)

A Darn-Write run halted `blocked` on a one-line comment lint finding the cold gate fixer had already fixed in the worktree.
The fixer edited the comment without committing, ran `lym gate test --gate darn-write`, which failed on tests outside its report,
spent its whole time budget on those, and timed out with its edits uncommitted.
The gate arrived again and reported the same comment finding (`attempt=8 count=1`); the halt reason was `gate did not pass after 3 attempts`.
In `internal/loomshed/verifygate.go` the comment lint runs over the committed range and returns before `verifytree.Verify` reaches its dirty-tree check,
so the gate reported a finding fixed in the worktree and named no dirty path.

Provenance: task slug `farm-language-seam`, note `loom-halt.md`.

## What to do

- Check for a dirty tree before the comment and headroom lints, or name the dirty paths beside the lint findings.
- Name `lym loom lint-comments`, with the base the gate lints from, in the cold fixer prompt and in the writer prompts of gated rows.
- Make `lym gate test --gate <key>` lint comments from the same base as loom's verify gate, or print that it did not lint them.
- Tell the cold fixer to commit each reported fix before it runs a wider gate, and tell it its time budget.
- Say how a fixer treats a test failure outside its report: record it in the reply and stop, or fix it within a stated bound.
- Consider not charging a comment-lint-only rejection against the attempt budget.
