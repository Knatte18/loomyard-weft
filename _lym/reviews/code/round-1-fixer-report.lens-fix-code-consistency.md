```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F1 doc-comment fix (commit `9ae686301`) agrees with its sibling docs, callers and tests.

Findings whose set I left unchecked: none.

No findings.

- F1's set is the places that promise a refused bolt-hold slug has nothing lifted or cleared. The `Resume` doc was the only one that made the no-clear claim.
- `internal/tenderengine/doc.go:57`, `internal/tendercli/doc.go:51-52` and the resume help text at `internal/tendercli/cli.go:269-273` say only that the slug is refused, so they still agree.
- The inline comment above the pre-check in `internal/tenderengine/resume.go` agrees with the new sentence.
- The change is comment-only, so it affects no caller or test.

Tool calls:
1. Searched the sibling package docs, `tendercli`, `docs` and the root markdown for bolt-hold and no-clear claims; my context did not show `tendercli`'s docs or the markdown.
2. Read the resume help text in `internal/tendercli/cli.go` and the bolt-hold paragraph in `internal/tendercli/doc.go`; the search showed only single matching lines.

I created no throwaway repository.
