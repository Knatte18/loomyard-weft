# Verify gate checks for a dirty tree first; fixers see its comment lint

The darn verify gate rejected rounds on comment line findings that the cold fixer could not see and, in one case, had already fixed.
The gate's comment lint reads only the committed range, from the merge base.
A fixer that edited a comment and left it uncommitted got the same finding back, with no dirty path named.
A fixer that checked its work with `lym gate test --gate <key>` saw a pass, because that call linted comments only against HEAD.

## What changes

- **Verify gate (`internal/loomshed/verifygate.go`).**
  Each arrival now checks for uncommitted or untracked paths before the headroom and comment lints.
  A dirty tree fails the arrival with its paths, and neither lint nor verify command runs.
  The comment lint's findings now close with the `lym loom lint-comments --base <base>` call that lints the working tree from the commit the gate linted from.
- **`lym gate test --gate <key>` comments lint (`internal/gatecli`).**
  The `comments` lint step now lints the working tree from the merge base with the pair's parent branch, the base the darn gate lints from.
  It now reads the branch's committed comments too, and its way forward names `lym loom lint-comments --base <base>`.
  Outside a hub or with no parent branch it lints from HEAD as before.
  When the merge base cannot be read it prints a line saying it lints only the changes since HEAD.
  The `pattern` and `tiers` steps are unchanged.
- **Cold fixer prompt (`internal/gatefixer`, `contracts/stencils/gatefix`, `contracts/stencils/webster`).**
  - `PromptInputs` gains `Timeout`, and the shared cold frame states it as the fixer's time budget.
    Every caller passes the timeout it already gives the spawn.
  - The frame gains a section saying a comment line finding is checked with `lym loom lint-comments`, given the `--base` the report names.
  - The darn and webster verify-fix bodies tell the fixer to commit each fix before it runs the wider gate call.
    A failure that call reports outside the fixer's report, and that the fixer's edits did not cause, goes in the reply, and the fixer stops there.

## Design decisions

- **Dirty check first, not dirty paths beside the findings.**
  The lints read commits, so findings from a dirty tree can be stale either way.
  One verdict telling the writer or fixer to commit gives the next arrival findings that match the tree.
- **The verb and its base travel in the findings.**
  Gate findings are what both the cold fixer's report and the writer's re-prompt carry, so naming `lym loom lint-comments --base <base>` there reaches every gated row's writer and fixer.
  No writer stencil was changed.
- **A comment-lint-only rejection still counts against the attempt budget.**
  This change removes both causes of the wasted attempts the reports describe: the dirty tree and the fixer's blind check.
  Not charging lint rejections would let a writer that keeps adding bad comment lines loop without bound.
- **The time budget renders as "not set" for a zero timeout,** instead of refusing the render, so no caller or test that passes no timeout breaks.

## Tests

- `TestVerifyGate_RoundScenario`'s first round now commits a wrapped comment, fixes it in the worktree without committing, and expects a dirty verdict naming the file and no lint finding.
  On the code before this change that step fails, since the gate returns the stale lint finding.
  The same round then restores the committed comment and expects the finding and the `lym loom lint-comments --base <merge base>` call.
- `TestGateTest_DiffBaseDerivation` gains a step in a pair worktree.
  It commits a wrapped comment and expects `--gate` with a `comments` lint to report it with the merge base in its way forward.
- `TestRenderPrompt` asserts the rendered time budget, and the stencil marker table lists the frame's `time_budget` marker.

## Merge danger

**Door:** two-way
**Blast radius:** gate
