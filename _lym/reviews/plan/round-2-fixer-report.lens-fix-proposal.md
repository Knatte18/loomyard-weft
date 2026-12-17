```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the reviewer's proposal for F8 as carried out in card 16.

no findings

I looked for a way the proposal breaks and found none:
- **Callers:** `gocmdenv.Local` has two production callers, `dependencies.go:414` and `language.go:128`. Both move under card 16, and no plan card mentions `gocmdenv` outside card 16.
- **Converted test row:** the wanted output, `GOFLAGS=-mod=mod -mod=readonly` then `GOTOOLCHAIN=local`, matches what `pinned(env, true)` produces for that env.
- **Dropped row:** `LocalReadOnly_AppendsToTheLastGoFlagsValue` still covers "toolchain entry appended last".
- **Docs:** the `gocmdenv` lines in `docs/overview.md`, `docs/shared-libs/README.md` and `PATTERN-leaf-packages.md` describe the pins without naming `Local`.
- **Card 17:** its claim and its list stay consistent once card 16 deletes `Local`.

Tool calls:
1. A grep for `gocmdenv\.Local` over all Go files, because the earlier search left out `tools/` and the nested modules.
