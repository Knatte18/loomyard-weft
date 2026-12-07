```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check, confirming each set-shaped finding's fix covers every member.

Unchecked findings: none. F5 was left to the parent and is not part of the change set.

No findings.

- F1: the token-kind consumers are covered. Only the `import(...)`/`require(...)` case should accept `tokenTemplate`, and the lexer comments, `doc.go` and the summary agree.
- F2: closing tags, fragments included, take the `<` rule.
- F3: `readChain` has one external caller and `configReader` one constructor, and both are updated.
- F4: `paths` and `baseUrl` are the only path settings the reader reads. The whole-run reason lists in `doc.go` and the summary include the new reason, and `gatecli/doc.go` and `docs/` enumerate none.

Tool calls (no throwaway repositories created):
1. Grepped `internal/typescriptimpact` for token kinds, `readTemplate`, `readChain` and `configReader{`, because the context lacked an exhaustive site list after the edits.
2. Grepped `docs` and `internal` for other descriptions of the specifier forms and whole-run reasons, because the context held only the package's own files and the summary.
3. Read the typescript paragraph of `internal/gatecli/doc.go` and grepped `docs/languages.md` and `docs/overview.md`, because those texts were not in the context.
