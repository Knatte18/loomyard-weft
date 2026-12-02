```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

Task: check the F1 fix (null `warp_exclude` held as no path) covers every member of its set.

- F1's set is the null spellings of `warp_exclude`: empty, `~`, `null`, `Null` and `NULL`. `list.ShortTag()` resolves every one to `!!null`, so the guard covers all of them. The test pins the empty and `~` forms.
- F1's second set is the sites that read the list node's `Value` as paths. The only one is `internal/fabricengine/reinterpret.go:52`, which the fix guards. `warpexclude.go` and `config.go` use the key name and read the loaded config, not the node.
- F2 is `decision`-class and held by the parent, so I did not check it.

Throwaway repositories created: none.

Tool calls:
1. grep for `ExcludeListKey` and `strings.Fields(...Value)` across `internal/`. I used it to find every site that reads the list node as paths, which my context lacked.
