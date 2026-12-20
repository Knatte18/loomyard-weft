# Gate fixer reply

No source change and no commit; the worktree is clean at `4ae5afbc2`.

## Left

`cmd/lym.TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain`: left, because no source change fixes it.
It still fails on the farm host septim:

```
/srv/lf/gocache/e3/e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855-d:1:1: expected 'package', found 'EOF'
-: package ; expected package tree_sitter_typescript
```

The package loader read an empty file from septim's Go build cache (`e3b0c442…` is the hash of empty content) while loading `tree_sitter_typescript`, before the guard analysed any code.
`lym gate test --gate darn-guards --host local` passes all its tests, this one included, on the same tree.
The inference is that septim's build cache or the loader on that host is at fault, not the change, whose touched files are `internal/tendercli` tests.
If the gate runs this guard on septim again, it will likely fail again until the operator looks at `/srv/lf/gocache` there.

## The row's own gate

`lym gate test --gate darn-write` exits 0, with every run carried from earlier passes of this tree or empty.
