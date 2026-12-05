```yaml
lens: fix-code-correctness
outcome: reported
```

No findings.

- The change set is comment text only: the `Parked` field comment in `task.go` and the `UpsertPayloadKeys` doc comment in `store.go`.
- No function, branch, signature or test changed, so there is no code path to run and no caller to break.
- `go vet ./internal/boardengine` passed and `lym loom lint-comments` returned `ok: true` after the line-length split, both visible in context.
- The new comments match the behaviour the review describes for `checkParkChanges` in `park.go:58`, which passes the operator and every orch strand.
- I did not open `park.go`, so I took that behaviour from the review text, not from the code.

Further tool calls: none. Throwaway repositories created: none.
