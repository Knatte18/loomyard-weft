```yaml
lens: code-correctness
outcome: reported
```

Task: check the correctness of each function and branch the diff changes (code-correctness lens).

**List: each function or branch, the case I ran, and the result**

- `kindNamed`, match branch, `ScopeKinds()` with `"python-test-files"`: `kindsOf` builds `[0,1,2,3]`. `ScopeKind(3).String()` reads `scopeKindNames[3]`, which is `"python-test-files"`, so the call returns `ScopePythonTestFiles` and nil, as `slices.Index` did. Correct.
- `kindNamed`, match on the first entry (zero kind), `RedFirstKinds()` with `"none"`: it returns `RedFirstNone` (0) and nil, the same as before. Correct.
- `kindNamed`, match on the first entry, `ToolchainKinds()` with `"go-env"`: it returns `ToolchainGoEnv` (0). The `none`-less list still lines up, because `kindsOf` indexes `toolchainKindNames` directly. Correct.
- `kindNamed`, early match leaves `names` partly filled (`DependencyKinds()` with `"go-sum"`): `names` is read only on the refusal path, so the partial fill never shows. Correct.
- `kindNamed`, refusal path, `ScopeKinds()` with `"rust-crates"`: the loop finishes with `names = ["whole","go-packages","dotnet-projects","python-test-files"]` in kind order. That is the old `scopeKindNames` exactly. It returns 0 and `its scope kind "rust-crates" is no kind lym declares; want one of whole, go-packages, dotnet-projects, python-test-files`, which matches the old text byte for byte. Correct.
- `kindNamed`, empty name `""`, `ExtrasKinds()`: no kind's `String` is empty, because every `*KindNames` slice holds non-empty names. It refuses with `want one of none, go`, as `slices.Index` returning -1 did before. Correct.
- `kindNamed`, empty or out-of-range kind list: this cannot happen. `kindsOf` gives `K(i)` for each `i` in `range names`, so every `String()` indexes inside its slice, and every slice is a non-empty package literal. There is no panic path. Correct.
- `kindNamed`, generic constraint: each kind type has a value-receiver `String`, so `ScopeKind` and the others satisfy `~int` plus `fmt.Stringer`, and `K` is inferred from the `[]K` argument. Correct.
- `parseRow`, the four gate kind calls: the arguments change only from a name list to a kind list, and errors are still wrapped with `refusal("%w", err)`. Correct.
- `parseFarm`, the toolchain and dependency calls: errors still go back unwrapped to the caller, as before. Correct.
- `ScopeKinds` through `DependencyKinds`: only their doc comments changed, and the bodies are unchanged. Correct.

**Findings:** none.

Tool calls: none. Every definition I needed (the kind types, the name slices, the `String` methods, `kindsOf`, `kindNamed` and the call sites in `internal/langtable/langtable.go`) was already in the inherited context.

Throwaway repositories created: none.
