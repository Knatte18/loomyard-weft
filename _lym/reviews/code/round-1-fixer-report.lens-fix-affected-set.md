```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

Task: rerun the set searches behind F1, F2, F4 and F6 and check the fix covers every member.

- **F1:** the `appendUnknown` callers in `internal/heddleengine` are `Entry.MarshalJSON` (`store.go:61`), `Store.MarshalJSON` (`store.go:110`) and `Condition.MarshalJSON` (`condition.go:39`). The fix sits in `appendUnknown`, so all three are covered. `internal/boardengine/registry.go` has its own separate `appendUnknown`, which is outside this finding.
- **F4:** `layerWarnings(` is called only from `listCmd` and `getCmd` (`verbs.go:178` and `verbs.go:224`). Both use `c.layerWarnings`, so no caller is left on the old signature.
- **F6:** no other heddle layer description still says two layers. `docs/overview.md:378` already names three, and the glossary row now does too.
- **F2:** only `machine.json` in `{lym_config}` had a grant before, and the new `operator-instructions` row beside it covers `heddle.json`. A grep of `internal/areaengine/*.go` for heddle found no other list that pins the grants.
- **Left unchecked:** F3, F5, F7 and F8. Each is a single site, so there is no set to rerun.

Calls made:
1. Grep for layer descriptions, `machine-record`, `machine.json` and the `appendUnknown` and `layerWarnings(` callers, to rerun the F1, F2, F4 and F6 sets. My context held only the files I had read, not a repo-wide search.
2. Grep for "two layers" and "ships in its binary" in docs and Go, to find any other two-layer heddle description for F6.

No throwaway repositories created.
