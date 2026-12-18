```yaml
lens: fix-code-consistency
outcome: reported
```

No findings.

Sets checked:
- **F1, seam callers:** `LineUndelivered` has one implementer, `internal/beamcli/dobbyagents.go`, and one test wiring, `triageagent_test.go:85`. Both use the new `TriageLineReading` shape, and the fake's old `undelivered` field has no remaining reference.
- **F1, docs:** the cap's "since a line was last read as taken" wording in `triageagent.go:55` and `loop.go:642` still holds, because only a `Taken` reading resets it. `internal/shuttleengine/doc.go:414` says `PromptTaken` "reads the same turn start". That is still true, since it now matches through the shared `promptTurnMatch`.
- **F3, `PromptTaken` callers:** its only caller is the beamcli seam.
- **F2, the `Ended` key:** this check rests on the transcript's earlier grep, not a new search. That grep showed `endTriageAgent` as the only code that sets `Ended`.

Calls used:
1. A repo-wide grep for `LineUndelivered`, `PromptTaken`, the old `undelivered` field and the restart wording. My context didn't hold the sibling callers or docs outside the changed files.

No throwaway repositories created.
