```yaml
lens: fix-consistency
outcome: reported
```

No findings.

Task: check the F1 change set (`d16b37572`) for agreement with its surroundings.

- `both-windows.json` is referenced nowhere now, outside `.git`, `_lym` and `.lym`. The earlier grep and this one found no leftover reference in tests, docs or `source.yaml`.
- The `source.yaml` header says each recording is cut to its windows, and the one remaining entry matches it.
- The `selfReadingNow` comment ("within the window of every reset the recorded answers name") still holds, since the live answer's seven-day reset is 2026-12-09.
- The table check in `TestParseUsageAnswer_RecordedAnswers` expects exactly the one file left in the directory.
- The `taken` row in `TestClaude_SelfTakenReading` has the same stored five-hour window as `stale`, plus the live seven-day window.

Calls made:
1. `grep -rn "rebuilt\|usageendpoint"` over `internal` and `docs`: to look for stale references to the rebuilt recording outside the changed files. Nothing relevant turned up.

No throwaway repository was created.
