# loom: run fmt and lint-comments on the code checkout from the weft

A session anchored at a worktree's records sibling (the weft) could not use `lym loom fmt` or `lym loom lint-comments`.
Both took the sibling as their own worktree:
`fmt` refused the code files as outside it, and `lint-comments` linted the sibling against a base it does not hold.

Both verbs now run from the anchored directory, any directory below it, or anywhere in the records sibling,
and act on the same code checkout from each.

- `fmt` still resolves a relative path against the caller's directory.
  From the records sibling, name a code file by its absolute path.
- A `fmt` refusal now names the worktree it checks files against.
- A `lint-comments` findings answer now carries the `worktree` field.

Closes #413

## Design decisions

- `loomCLI.arm` and the pre-run reconcile resolve these two verbs through `lymcwd.ResolveWithin`.
  Every other loom verb it arms keeps the strict `lymcwd.Resolve`.
  `verbActsOnWorktreeFiles` is the one list of the verbs that differ.
- `PATTERN-cwd-resolution` is loosened to allow this.
  `ResolveWithin` was limited to read-only verbs;
  it now also admits a verb that rewrites only files its caller names inside the worktree, as `fmt` does.
- `lym creel post` is unchanged and no prompt text is added.

## To check by hand

- The wider caller rule for `ResolveWithin` loosens a pattern:
  confirm the wording in `pattern/PATTERN-cwd-resolution.md`, the `ResolveWithin` doc comment in `internal/lymcwd/lymcwd.go`,
  `docs/overview.md` and `docs/shared-libs/lymcwd.md`.
- Caller-directory path resolution in `fmt`, in `internal/loomcli/armwithin_integration_test.go`:
  the case arms `fmt` in a subdirectory of the code checkout with the same file name at the anchor,
  and expects only the subdirectory's file to be rewritten.
  Check that this is enough coverage; no case passes a relative path from the records sibling.

## Merge danger

**Door:** two-way
**Blast radius:** loomcli
