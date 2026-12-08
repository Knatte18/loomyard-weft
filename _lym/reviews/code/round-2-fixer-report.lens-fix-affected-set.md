```yaml
lens: fix-affected-set
outcome: reported
```

The fork checked F11 and F12 for any affected place the fix missed: no findings.

List of findings left unchecked: none. F13 and F14 are decision-class and the fix did not touch them, so they are outside this lens.

- **F11:** I searched the Go and markdown files for the compaction-rule names: `CompactionDue`, `compactionDue`, `othersLive`, `pruneDue`, `StoreCompactionFor` and `RecordedTimes`.
  - `CompactionDue` has no caller left anywhere, `PATTERN` files included, so making it unexported is safe.
  - The engine uses `othersLive` only to compute it (`internal/fabricengine/housekeeping.go:100`) and to pass it to `StoreCompactionFor` (`:115`).
  - No `pruneDue` remains and the engine makes no compaction decision of its own. Every rule site and caller is covered.
- **F12:** I searched for the places that describe the run unit or what `lym report landed` reads: `internal/reportengine/doc.go:32`, which the fix changed, and `pattern/PATTERN-pair-remote.md:174`, which the earlier round already rewrote.
  - `internal/reportcli/doc.go:8` and the `landed.go` help text only call the output "archived runs". They make no claim that every tag ever made is read, so neither goes stale.

I created no throwaway repositories.

Tool calls:
1. Searched for the F11 rule names across Go and markdown files, because my context did not show the files outside the changed set, such as the `PATTERN` docs.
2. Searched for the run-unit wording and `report landed` across the repo, because my context did not show which other docs describe what a report covers.
