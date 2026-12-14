```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, I found what reads, asserts or describes it, and flagged any of those the diff leaves wrong.

**Affected set per change**
- **New `recur` field.** Accepted on upsert, carried on `Task` and `BriefTask`, merged by replay.
  - Covered: `UpsertPayloadKeys`/`upsertAllowedKeys`, the replay table (which also feeds `changedFields`), the `--text` render, `boardcli` `doc.go`, `boardengine` `doc.go`, the upsert `Use`/`Long` help, and `normalizeTask`.
  - Covered by `changedFields`: `judgeIntakeChange` and `judgeTriageSkip`.
  - NOT covered: `judgeIntakeAdd` has a deny-list of fields a new intake note may not carry, and `recur` is not on it (finding 1).
  - Not needed: `scopeChanged`, since a note is never run-held.
- **Filing that creates and releases tasks without the operator.**
  - Covered: `applyDraftRule`, `stampReleases`, `checkParkedReleases` and `checkTaskCreation` through the critical section; the hub event through `WithWhy`.
  - NOT covered: `stopclass`'s settlement table has no row for it, which `PATTERN-autonomy-table` requires (finding 2).
  - NOT covered: the outsider mark is not carried to the filed task. Context: the triage strand's create path refuses outsider notes outright (`triageguard.go` `judgeTriageCreate`); the filing has no such check (part of finding 1).
- **Triage listing leaves recurring notes out (`dobbytriage.go`).**
  - Covered: overview.md and the `triageNotes` comment.
  - NOT covered: `beamcli` `doc.go` and `dobbyengine` `doc.go`, which state what is listed and covered (finding 3).
- **Rename `raddleFiled` → `releasedFiling`.** The other `raddleFiled` names (in `loomshed`, `loomcli`, `autonomyengine`) are unrelated symbols. Covered.
- **Done-status helpers moved from `store.go` to `task.go`.** Same package, `task.go` is at 691 lines, ratchet entry lowered. Covered.
- **`Deps.FileRecurring` wiring.** `dobbydeps.go`, `dobbyintake.go` header, `dobbyengine` `doc.go`. Covered.
- **Board-tidy stencil line.** Adds a rule and weakens none. Covered.
- **Upsert `Long` help trimmed.** The `owner_machine` and `beam` lines moved to `boardcli/doc.go` (the handler's focus area 7, not this lens's).
- **Commit trailers.** No `Pattern-Departure`, `Loosened-Check` or `Root-Cause` trailers in the range. The ratchet entries are only lowered. Nothing to judge.

**Findings**

1. **BLOCKING, design, `internal/boardengine/intakeguard.go:129-131` (with `internal/boardengine/recur.go:150-163`).**
   - The intake strand can add a recurring note, so text an outsider wrote becomes a released task every period, unattended, without its outsider mark.
   - `judgeIntakeAdd` refuses a new note carrying status, run_settings, depends_on, project, lane, order, recipe, priority, front or discussed, but not `recur`.
   - `checkIntakeStrand` marks such a note `OutsiderText` (`intakeguard.go:103-108`).
   - `recurDue` ignores `OutsiderText`, and `recurringTaskFields` copies the body but not `OutsiderText`, so the filed task loses the mark.
   - The triage strand's create path refuses outsider notes (`triageguard.go:202`); this path is a bypass of that guard.
2. **BLOCKING, design, `internal/dobbyengine/recur.go:12-21` and `internal/boardengine/recur.go:118-145`.**
   - `PATTERN-autonomy-table` says: "A site whose action the table lacks gets a row with today's behaviour in the same change."
   - The filing creates and releases a task with no operator act, at every autonomy level.
   - `stopclass` has no row for this action; the nearest is `ActionReleaseDraft` (`stopclass/actions.go:47-51`, `:319`). No `stopclass.Decide` call is made, and no row is added.
   - Related: any session can set `recur`, and `checkTaskCreation` checks the write as the dobby's own session, so a run agent that may not create a task can get one created and released through a recurring note. The handler's holistic review owns that part.
3. **LOW, consistency, `internal/beamcli/doc.go:22-31` and `internal/dobbyengine/doc.go:868-875`.**
   - These docs say the triage reads "every open board note" and list what is not covered: `triage_skip`, Sketch, outsider_text, park.
   - The diff now leaves recurring notes out of `triageNotes`, and neither doc says so. Only the function comment and docs/overview.md were updated.

Tool calls:
1. grep for `triage_skip` and `raddleFiled` across the repo: to find the docs, stencils and tests that mirror the upsert key list, and leftover old-name references.
2. grep of glossary, stopclass, `beamcli` `doc.go`, store/replay tests and the board skill: to check the members of each key-list set.
3. Read of `beamcli/doc.go:22-40`, the board skill's field lines and `dobbyengine` `doc.go`'s triage section: to check the triage-coverage docs.
4. grep of `stopclass/actions.go` for release rows, plus the `PATTERN-autonomy-table` background: to check whether a table row exists for the new action.

I created no throwaway repositories.
