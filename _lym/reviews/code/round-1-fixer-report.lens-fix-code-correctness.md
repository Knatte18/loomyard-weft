```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code the fix changed (lens `fix-code-correctness`).

no findings

I traced these paths through the changed code, and each gave the right result:

- **Commit does not land:** `unlanded` is true, so `outcome.PutBack` restores the `committed` files alone and unstages them.
- **Commit lands but a later step fails:** `unlanded` is false, so nothing is put back.
- **Uncommitted card files:** `PutBackUnasked` skips them because `uncommitted` is in `leave`. The `tidy.go` assertion was seen to fail with that exclusion removed.
- **Untracked directories and renames:** `DirtyPaths` and `Status` report them differently only for collapsed untracked directories, which the extension check skips.
- **`Step.Run`:** both former `putBack` sites now call `PutBack` with `outcome.Rewritten`. An empty list is safe, since `UnstagePaths` returns early.
- **`settledTree` callers:** both pass `left` to the guards and `settled` to the tree record. When the formatting changes nothing, the two are equal.

I ran no test for the put-back after a commit that does not land, or for the tree record in `settleLiveFixer`; those two I checked by reading only.

Tool calls made: none.
