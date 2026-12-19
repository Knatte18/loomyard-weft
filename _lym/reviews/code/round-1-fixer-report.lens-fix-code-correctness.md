```yaml
lens: fix-code-correctness
outcome: reported
```

Task: I checked the correctness of the code the fix changed.

no findings

The only code change is one comment line on `staleHub`, "The test binary builds its template once, however many tests copy it." It holds: `templateFor` (`internal/hubforge/template.go:185-206`) caches the template in a per-registration slot under a mutex. A failed build is not retried either, so it never builds a second time. No signature, behaviour or test changed, so there is no caller to check and no added test to break.

The counts in the new `summary.md` bullet also match the code. `commitBoardBeamSettings` makes four git calls: add, commit and rev-parse in `CommitFile`, then the remote removal. Three repeated rows give 12.

Tool calls:
1. grep of `internal/hubforge/template.go` for `Registration` and `CopyRegistered`, because the context did not show how templates are cached.
2. grep for `templateFor` (and `InstallReplay`), because the first result stopped short of the caching function.
