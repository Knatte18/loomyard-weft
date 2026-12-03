```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the F10 change (redundant guard row removed, its kept-reason assertion moved).

Findings left unchecked: none. F10 is the only finding, and I reran its search.

no findings

- The search shows no remaining reference to `RemoveKeepsATaskBranchHoldingUnlandedWork` or `guard-remove-unlanded` in `*.go` or `*.md`.
- The removed doc-comment sentence's twin now sits on `TestRemove_ArchivesTheRecordsTipAndTearsThePairDown`.
- In the engine tests, the `CodeBranchKeptReason` assertion now appears only at `internal/fabricengine/broadflows_test.go:256`. The other test uses the search found are `internal/fabriccli/removefields_test.go` and `internal/fabriccore/removal_test.go`, and the fix did not touch them.

Throwaway repositories created: none.

Tool calls:
1. `git grep` over `*.go` and `*.md` for the removed row name, its slug, "keeps the branch" and `CodeBranchKeptReason`. My context only had a search of `internal/*.go` for the kept-reason field, taken before the edit.
