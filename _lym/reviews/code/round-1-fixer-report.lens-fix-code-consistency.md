```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the fix's change set (F1, F2, F3).

Findings whose set I left unchecked: none.

no findings

- **F1:** The only reader of an entry's owed-since date outside `pushledger` is `internal/dobbyengine/pushsummary.go`, and it now calls `Entry.OwedSince()`. The remaining `FirstOwed` uses set it, clear it, compare it or schedule pushes from it. `internal/pushledger/doc.go` and the `SyncStatus` doc still agree with the code.
- **F3:** Outside `docs/research` records, nothing still describes the clear time as written or read. The remaining mentions are the retired-file skip and its test.
- **F2:** The description's text on `Entry.OwedSince` and the retired `clear.json` agrees with the code in context.

Throwaway repositories created: none.

Tool calls:
- grep for owed-since and first-owed readers and docs: my context's search covered only `internal` Go files for most of these terms.
- grep for clear-time descriptions across Go, Markdown and YAML: my context's search did not cover YAML, all directories or these other phrasings.
