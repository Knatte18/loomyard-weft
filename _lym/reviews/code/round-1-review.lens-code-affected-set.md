```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, I traced what calls, reads or describes it and checked whether that set is left wrong.

**Per change, the set found and whether it is covered:**
- `checkTaskCreation` gained the `triageStrand` parameter. Its one caller is `board.go:224`, updated. Its test, `taskguard_test.go`, drives it through the `Board` facade and gains a row. Covered.
- `mergeOrders` now calls the pure `mergedOrder`. `mergeOrders` has one caller, `store.go:1313` (`MergeTasks`). `mergedOrder` has two: `merge.go:98` and `triageguard.go:214`. Behaviour is unchanged for a nil or untouched order. Covered.
- New field `Config.TriageListing`, set only in `boardcli/cli.go:213`. Nothing reflects over `Config` (no `//lym:seam boardengine#Config`). There is a second board opener, `retrocli/cli.go:248` `openBoard`, which wires `IntakeListing` for intake but not `TriageListing`. Not covered: see F1.
- `refuseRunSettingsCaller` now lets a triage-role session through. Its one caller is `runsettings.go:103`. Its own doc comment (`runsettings.go:172`) still says every other slugged session is refused. Not covered: see F2.
- `agentname.RoleTriage`: role tables exist in `agentconfig/config.go:55` and `hubevents/importance.go:27`. The answer key gives `agentconfig` to the second part, and adding triage to `decidingCallers` is no forced edit, since intake is absent there too. Covered.
- `lymdirs.TriageRecordName` is a new never-tracked file under `.lym/beam/`. `pattern/PATTERN-lym-files.md:22-28` lists the run-related caches under `.lym` and names `beam/intake.json` but not `beam/triage.json`. Not covered: see F3.
- `hubgeom.TriageRecordPath` is used only by `boardcli/cli.go:218`. The dobby's `Geometry` struct (`dobbygeom.go:74`) holds `IntakeRecord`; a matching triage field belongs to the second part's writer. Covered for this part.
- `boardengine/doc.go`, `boardcli/doc.go` and the `board.go` critical-section doc are updated in the diff. Covered, apart from F2's function doc.
- Commit messages and the change description: neither has a `Pattern-Departure`, `Loosened-Check` or `Root-Cause` trailer, and the claims match the diff. One exception: the summary's "Every other run agent stays refused, including a triage-role name on a board with no record reader" holds only for a name that carries a slug (folded into F1).
- Stencils: none changed. Declared PATTERN changes: none declared.

**Findings:**

F1 — MEDIUM, design — `internal/retrocli/cli.go:248-264`
`openBoard` gives a triage-role session a board with no `TriageListing`, so the guard does not run on the retro verb's write.
- Evidence: `retrocli/cli.go:256-262` wires only `intakeagent.IsStrand` → `IntakeListing`. `retrocli/cli.go:162-166` opens that board and calls `board.UpsertTask(plan.TaskFields(body))`, which files a task.
- For the prime's triage strand, a name with no slug such as `ly:triage`, `IsRunAgentSession` (`taskguard.go:15-17`) is false, so `checkTaskCreation` passes and the strand can create a non-darn task outside its listing.
- The board entry's Delivers says "a board opened by a session of the `triage` role reads the triage record", and the intake precedent wires both openers.
- Fix: in `openBoard`, set `cfg.TriageListing` for a triage-role strand, as `boardcli` does. That means sharing a reader built from `hubgeom.TriageRecordPath` and `boardengine.ReadTriageRecord` rather than repeating the closure.

F2 — LOW, consistency — `internal/boardcli/runsettings.go:165-173`
The doc comment of `refuseRunSettingsCaller` still ends "Every other session whose strand name carries a slug is refused."
- The diff's early return at `runsettings.go:179-182` lets every triage-role session through.
- Fix: add a sentence saying that a session of the triage agent's role passes, since the board's triage guard judges its profile and refuses `run_settings` and `account`.

F3 — LOW, consistency — `pattern/PATTERN-lym-files.md:22-28`
The list of run-related caches under `.lym` names the intake agent's `beam/intake.json` but not the triage record `beam/triage.json` that `lymdirs.TriageRecordName` adds (`lymdirs/dirs.go:126-128`).
- The answer key's Constraints name `PATTERN-lym-files` for this record.
- Fix: add "the triage agent's `beam/triage.json`" beside the intake entry.

**Tool calls:**
1. Grepped the callers of `checkTaskCreation`, `mergeOrders`, `mergedOrder` and `refuseRunSettingsCaller`, `LymDirName`, role enumerations through `RolePiecer`, and `Config` seam markers: the manifest held the definitions but not these repo-wide uses.
2. Read `hubevents/importance.go` and grepped the markdown that names `intake.json`, to check the role-list and `.lym` file docs the new role and record touch.
3. Grepped every other user of `IntakeRecordPath`, `IntakeListing` and `IntakeRecordName`, to find board openers and docs that mirror intake.
4. Read `retrocli/cli.go` `openBoard` and `hubgeom/dobbygeom.go` `Geometry`: the second board opener and the dobby geometry were not in the manifest.
5. Grepped `retrocli` for `openBoard` callers and board writes, to confirm that the retro board writes tasks.

I created no throwaway repository.
