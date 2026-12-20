```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the diff to `internal/hubgeom/primeofhub.go` and its test step.

**Cases I ran through the code**

- **`PrimeOfHub`, hub path cannot be read** (missing hub, so `os.ReadDir` fails): returns `read the hub …: %w`. Correct.
- **`PrimeOfHub`, empty hub directory**: `primeNames` stays nil, so the `case 0` error comes back. Correct.
- **Bolt directory child** (`_bolt`): skipped before resolve, as before. Correct.
- **Records sibling child** (`tenter-weft`): resolves, then `RecordsWorktree` gives `hub/tenter-weft-weft`. That path is absent, so the child is skipped. Correct. This also closes an old path where a sibling sorting first could have named `&lt;prime&gt;-weft` as the prime.
- **Foreign standalone clone with no `-weft`** (the Seen case, `loomyard-frozen` before `tenter`): `os.Stat` fails, so the child is skipped. `tenter` and its task worktrees each add `tenter`, deduplicated to one name, so `NamedWorktree(hub, "tenter")` is returned. Correct.
- **Hub prime whose own `-weft` is deleted, with task pairs that keep theirs**: the prime is skipped. Each task worktree's `PrimeName` still returns the prime's name, so it resolves. Correct.
- **Hub prime with no `-weft` and no other pair**: `case 0` error, where the old code resolved it. This is behaviour, not a code error; I leave it to the scope lens and the handler.
- **`os.Stat` fails with something other than not-exist** (permission denied on the sibling): the child is skipped silently. Its error is not reported, and the hub may end in the `case 0` error with no cause named. LOW at most; I am not filing it.
- **Foreign clone that has a `-weft` directory** (the test's second half): its own main worktree is `0-foreign-clone`, so two names come back and the `default` error names both. Correct.
- **Child that is a linked worktree of an outside repository and has a `-weft` sibling**, main worktree `/elsewhere/foo`: `PrimeName` returns `foo`, a base name that is no child of the hub. Two outcomes are wrong (finding 1):
  - If it is the only name, `NamedWorktree(hub, "foo")` returns a Location for `hub/foo`, which does not exist. `NamedWorktree` needs no worktree on disk.
  - Alongside the hub's prime, the error names `foo`, which is nowhere in the hub. The way forward cannot be acted on.
- **Same case where the outside main worktree's base name equals the hub prime's** (say `/elsewhere/tenter`): the name collapses into the real prime's in `slices.Contains`. The returned prime is still correct, but the foreign child is never reported. No wrong result, so no finding.
- **`PrimeName` fails or `ResolveWorktree` errs**: `continue`, as before. Correct.
- **Test step on the pre-change code**: `geometryHub` is anchored at the prime's root, so the old code resolves `0-foreign-clone` first and the first assertion fails. Both `t.Cleanup` calls run when the subtest ends, before the shortname step. Correct.

**Findings**

1. LOW · design · `internal/hubgeom/primeofhub.go:39-45,51-55`
   `PrimeOfHub` never checks that the name `PrimeName` returns is a child of the hub.
   - A child with a records sibling that is a linked worktree of an outside repository yields its outside main worktree's base name.
   - Alone, that name resolves through `NamedWorktree` to a nonexistent `hub/&lt;name&gt;`.
   - Beside the real prime, the error names a directory the operator cannot find in the hub, so its way forward ("move each checkout that is not the hub's own out of …") gives nothing to act on.
   - Evidence: `internal/fabricengine/worktreelist.go:111-124`, where `PrimeName` returns the base name of the main entry wherever it lies. `internal/lymcwd/lymcwd.go:110-125`, where `NamedWorktree` needs no worktree on disk.
   - Fix: skip or report a `primeName` with no directory `hub/&lt;primeName&gt;`, or name the child directories in the error rather than the prime names.

2. NIT · consistency · `internal/hubgeom/primeofhub.go:52`
   The error says "more than one prime worktree with a records sibling", but the names it lists are the main worktrees the children resolve to. Those are not always the children whose records siblings passed the check; a task pair's sibling, for one, can name a prime whose own sibling is missing. The message describes the names imprecisely.
   - Evidence: the loop at `primeofhub.go:36-45` checks the child's sibling, then appends `PrimeName(location)`.

Tool calls: none. Context already held every definition I needed. I created no throwaway repositories.
