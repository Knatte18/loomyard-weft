# fmt and lint-comments reach the code checkout from the records sibling

A session whose working directory is a worktree's records sibling (`<name>-weft`) could not use `lym loom fmt` or `lym loom lint-comments` on the code it edits.
Both verbs resolved their cwd through `lymcwd.Resolve`, which takes the records sibling for a worktree of its own:
`fmt` refused every code file as outside the worktree,
and `lint-comments` linted the records sibling against a base commit it does not hold.
Nothing told the session to run them from the code checkout instead.

## What changes

- `loomCLI.arm` resolves `fmt` and `lint-comments` through `lymcwd.ResolveWithin`.
  A cwd at the anchored directory, below it, or anywhere in the records sibling now reaches the same code checkout.
  Every other loom verb keeps the strict `Resolve` gate.
- `fmt` resolves a relative path against the directory the caller stands in, as its help already promised;
  before, the cwd it used was always the anchored directory.
- The `fmt` refusal's way forward names the worktree it checks paths against,
  so a caller who names a file outside it sees which directory the verb meant.
- `lint-comments` help says where it runs from; its clean answer already names the worktree it linted.

## Design decisions

- The fix is in the verbs, not in prompt text telling a session which directory each verb wants:
  a verb that reaches the right checkout from either directory needs no instruction to get right.
- `PATTERN-cwd-resolution` limited `ResolveWithin` to read-only verbs, and `fmt` writes files.
  The background now admits a verb that rewrites only the files its caller names inside the worktree, as `fmt` does;
  `fmt` still refuses any path outside the worktree root, and writes no run state.
  `lymcwd.ResolveWithin`'s doc comment, `docs/overview.md` and `docs/shared-libs/lymcwd.md` say the same.
- `lym creel post` refusing a cwd other than the session's anchor is left as it is:
  the requested fix names only `fmt` and `lint-comments`.

## Tests

- `TestArm_WorktreeFileVerbsFromTheRecordsSibling` (tier 1) builds a checkout and its records sibling,
  arms each verb from the records sibling, and runs it:
  `fmt` rewrites a checkout file named by its absolute path, and `lint-comments` reports the checkout as its worktree.
  Both fail on the old resolver.
- `TestFmtCmd`'s refusal rows pin the way forward naming the worktree.

## Merge danger

**Door:** two-way
**Blast radius:** loomcli
