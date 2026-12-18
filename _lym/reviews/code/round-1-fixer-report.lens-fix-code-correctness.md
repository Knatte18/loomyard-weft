```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed.

no findings

- `internal/boardcli/cli.go`: with `policy` in the skip list, bare `board policy` and `board policy bogus` reach `GroupRunE` outside a repository. The topic verbs have other names (`notes`, `tasks`, `benches`, `operator-word`, `session`), so they still resolve `location` before `specHubOf` reads it. `TestCLITree_EveryCommand` failed on `board_policy/bare` and `/bogus` before the change, so it covers the defect.
- `contracts/specs/specs.go`: only comments changed. No signature or value changed.

Tool calls: none.
