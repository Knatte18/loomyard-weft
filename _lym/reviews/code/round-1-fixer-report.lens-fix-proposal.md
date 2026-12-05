```yaml
lens: fix-proposal
outcome: reported
```

No findings.

- **F1:** The deleted `ClearProjectRunStatus` leaves `clearEndedRunFacts` with other callers. `internal/boardengine/raddlefile.go` still calls it near line 340, in `EndRaddleEntry`.
- **F2:** The `split.*` retirements use the categories the keys held before. `refuseRetiredKeys` refuses only keys that carry a `RetiredWayForward` text, and the split keys have none, so run settings and profile blocks treat them as before. The `loomengine` and `configsync` rows ran red with the code broken and green when restored.
- **F3:** The restored fixture passes the flat-file subtests.
- **F4:** `lym loom validate-description` accepted `hub`.
- **F5:** Dropping the `raddleEntryTask` check and the `isTask &&` condition changes no path a filing can take, because `EndRaddleEntry` keeps the entry's kind.
- **F6:** Nothing to challenge in the `ClearDoneRun` doc edit.
- **F7:** The flattened subtest keeps the only row that pins the status claim. The shapes test never changes `StatusProducer` from the fixture's default `Raddle-File`, so the dropped row was a duplicate.
- **F8:** Nothing to challenge in dropping the `arras` row.

Further tool calls: none. Throwaway repositories created: none.
