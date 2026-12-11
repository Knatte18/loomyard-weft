```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F1 change set agrees with its siblings, callers, docs and cross-references, and that the fix reaches every member of the finding's set.

Sets left unchecked: none. The finding's set is the docs that describe the name lookup, plus the lookup's callers. I searched the `internal`, `contracts` and `docs` trees for `findRunningRunByStrandName`, "running run", "newest session", "has not marked its exit", "marks none" and `StrandName ==`. All three docs the review named are updated: `codeRunTentAccount`, `CodeRunConfinement` and doc.go. No other site still describes the name lookup.

Findings:

- LOW — `internal/shuttleengine/doc.go:126`, unchanged beside the fix: "An open records its strand's guid and name beside the session's launch files, which is how it is found."
  - Summary: after the fix, `findOpenSession` finds a session only by `record.StrandGUID`, so "and name … which is how it is found" no longer matches the code.
  - Twin: `openRecord.StrandName` and `openRecord.CreatedAt` (`open.go:57-62`) are now written by `Open` (`open.go:241`) but never read. The fix removed the newest-`CreatedAt` pick and the `StrandName` match.
  - Evidence: the changed `findOpenSession` matches only `ok && record.StrandGUID == strandGUID`.

Siblings checked that still agree:
- `collectAttachCandidates` (`attach.go:419-452`) says it skips "an unreadable or absent run.json … exactly as findRunByStrand treats it". That now matches `findRunByStrand`'s new handling of a directory with no record. Neither function counts such a directory.
- The `run.go:801` comment ("findRunByStrand cannot resolve its guid" when the save fails) still holds.
- The `ErrNoRunRecord` doc (`rundir.go:44-48`) still holds.
- The `FindRun` callers across `shuttleengine`, `websterengine` and `gatefixer` only depended on the absent-record count through the hedge text. That text says "damaged rather than absent", so it is consistent with skipping absent records.
- The doc comments on `hubgeom.CodeRunConfiner` and `gatecli.codeRunConfinement` do not describe the lookup, so nothing there went stale.

Throwaway repositories created: none.

Tool calls:
1. grep across `internal`, `contracts` and `docs` for leftover name-lookup wording, plus `open.go`/`doc.go` references to `strand.json`, `openRecord` and the exit marker. My context did not hold the files outside the changed set.
2. grep for the callers of `findRunByStrand`/`FindRun` and for prose about absent `run.json`, plus `hubgeom/coderun.go:1-25` and `gatecli/tenting.go:30-50`. This checked that callers and sibling docs agree with the new skip; my context did not hold them.
3. Read `attach.go:415-470` and `run.go:795-805`, which name `findRunByStrand`'s skip handling and its window and which my context did not hold.
