# Read PATTERN.md and pattern/ at the worktree anchor, then at the root

`PATTERN.md` and `pattern/` were read from the git worktree root only,
while everything else lym keeps in a worktree lies at its anchor.
A subfolder-anchored repository that had them at the anchor therefore ran as if it had no PATTERN entries.

They are now read at the anchor first, and at the worktree root when the anchor holds no `PATTERN.md`,
so a repository that has not moved them keeps working.
The harden sandbox root moves to the anchor too, so `lym harden` no longer creates a `.lym` directory outside it.

Closes #476

## Design decisions

- `internal/pattern` owns the lookup order: `TreeDirs`, `ReadOverview` and `InTree`.
  Reads from the working tree and from commits follow that order.
  The landing's merge overlap applies no order: it counts `PATTERN.md` and `pattern/` paths in both places.
- The fallback is decided by `PATTERN.md` alone, and each side of a comparison resolves it separately.
  The headroom lint therefore measures the overview's growth across a commit that moves it from the root to the anchor.
- The PATTERN directive stencils spell out both places in fixed text, with no interpolated path,
  so the prompt prefix stays the same across worktrees.
  The judge's and the fixer's directives inline no overview and depend on that wording to reach a root `PATTERN.md`.
- The harden sandbox root has no root fallback:
  `lym harden sandbox`, pair teardown and the fabric role guard look at the anchor only.
  In a subfolder-anchored worktree, a sandbox root already made at the git root is no longer cleared by them,
  and the role guard refuses a task session's mutating `lym fabric` verbs aimed into it.
- The role guard now finds the worktree that owns a sandbox root by walking up to the nearest worktree root,
  and compares against the sandbox root at that worktree's anchor.
- `.dev-bin` stays at the worktree root: it is this repository's own development build.

## To check by hand

- In a subfolder-anchored repository that still keeps PATTERN at its root,
  the judge and fixer directives must reach that `PATTERN.md`,
  and the `pattern/` pointer in the other directives must reach the background files beside it
  (`contracts/stencils/pattern/`).
  The new wording names the root as the fallback; confirm it reads right, since no agent run exercised it.
- A failed sandbox clear during pair removal must tell the operator to run the clear at the pair's anchor,
  not at the worktree root (`internal/pairteardown/teardown.go`).
  The message now names the anchor, and falls back to the worktree root when the anchor cannot be read.
- Confirm that the `RootAtASubfolderAnchorIsCleared` row of `TestClearWorktreeSandbox`
  covers clearing the sandbox at a subfolder anchor, both where the root is looked for and where the clear runs
  (`internal/pairteardown/sandboxclear_integration_test.go`).

## Merge danger

**Door:** two-way
**Blast radius:** hub
