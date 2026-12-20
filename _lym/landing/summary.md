# Keep lym's own `.lym/` from failing the Preflight worktree-clean check

A run could halt at Preflight on `?? .lym/`, reported as uncommitted code changes.
lym writes that directory itself, and only a line in the repository's `info/exclude` hid it from `git status`.

Closes #515

## What changes

- The worktree-clean check skips the anchor's `.lym` on the code side, whether or not an exclude line hides it.
- An unwire in one worktree now keeps the `.lym` exclude line while any entry, a real directory included,
  stands at `.lym` in a sibling worktree at the same anchor.
  It used to keep the line only for a link, which is one way the line went missing.
- lym's other links into the records worktree, such as `_lym` and `.scratch`, still fail the check when git lists them as untracked.
  The refusal now names them and the exclude lines to add, and says to neither commit nor delete them.
  When those links are the only dirt, Preflight drops its commit-or-stash advice.

## Design decisions

- The other links are refused rather than skipped:
  skipping them in this check alone would only move the halt to a later clean check.
- The refusal names the exclude lines themselves, not a command that restores them.

## To check

- Later clean and verify gates still count an untracked `.lym`: they read status through `verifytree.DirtyPaths`
  (`internal/verifytree/verify.go`), which has no `.lym` exemption.
  The unwire fix keeps the exclude line in place, but a `.lym` line removed by hand still halts a run at one of those gates.
- Other lym-owned entries are still refused: the check skips only `.lym` (`Clean` in `internal/fabricengine/warpclean.go`).
  Confirm that naming the missing exclude lines is enough for the `_lym`, `.scratch` and configured pathspec links.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
