```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that F1's fix covers every comment that still says only the operator changes a park.

**MEDIUM** — `internal/boardengine/board.go:100`
- Changed text it concerns: the fix's twin. It was left stale: `// It refuses an agent session's change to a park, and the release of a task under a park.`
- Summary: this has the same defect F1 names in the `UpsertPayloadKeys` doc. An orch strand is an agent session, and `checkParkChanges` now passes it.
- Evidence: `internal/boardengine/park.go:88` says "only the operator, or an orch on the operator's word, parks an entry or lifts a park". The `board.go:100` comment contradicts that, and the review's search missed it.
- Suggested text: "It refuses a change to a park from any session but the operator's or an orch's, and the release of a task under a park." Keep each line under 120 characters.

No other stale sites turned up in `internal/` or `cmd/`. The grep matched `park.go:88`, which is correct, and `park_test.go:108`, a row name that needs no change.

Tool calls:
1. `grep` over `internal` and `cmd` for the stale phrasings near "park". Nothing in my context held a repo-wide search.
2. `Read` of `board.go:96-103`, to see the context of the grep hit.

I created no throwaway repositories.
