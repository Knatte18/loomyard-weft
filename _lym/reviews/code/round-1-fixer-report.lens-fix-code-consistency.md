```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F1/F2 change set agrees with its callers, tests and docs.

Findings whose set I left unchecked: none.

1. **MEDIUM**: `internal/planglyph/repo.go:45`, `openRepo`'s doc comment.
   - **Problem:** it still says "It is this package's one call to quarry.Open." The fix moved that call into `openRepoWithGit` (`repo.go:56`), so `openRepo` no longer makes it and only delegates.
   - **Fix direction:** move the sentence to `openRepoWithGit`'s doc comment.

The other members of both sets agree with the change:
- **F1:** `index.Delta` and its doc comment, the `planindex` `Delta` interface doc, the `runplan/postbatch.go` comments, the two `failuretrace` callers and `scope.go`'s mention of `DeltaGit` failure all still hold. No source or doc outside `_lym` still names `runQuarryGit`.
- **F2:** nothing outside `gitexec` still refers to `CheckFloor` as a function. `TestCheckFloor`, which `docs/research/no-fake-other-modules/fabric-batten.md` names, keeps its name.

Tool calls:
- grep for `CheckFloor` and floor-error mentions: my context showed only the earlier grep, taken before the rename.
- grep for `Delta`, `EncloseAt` and `ErrQuarryUnavailable` callers and comments: my context lacked `index.go` and the `planindex` sites.
- read of `index.go`'s `Delta` and the `planindex` interface doc: neither was in my context.
- grep for `runQuarryGit` and `quarry.Open` mentions: my context lacked the docs-wide sweep.

I created no throwaway repository.
