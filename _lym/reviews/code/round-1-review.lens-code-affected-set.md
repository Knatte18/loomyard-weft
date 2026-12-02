```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I looked for everything outside its lines that reads, calls or describes what changed.

**Per change: what reads it, and whether it is covered**

1. **New keys `beam.intake_interval_min` and `beam.triage_wait_h`** (`internal/dobbyengine/template.yaml`, `config.go`)
   - Covered: `ConfigSpec` categories, the `LoadConfig` minimum checks, `defaultsWith` and the `TestLoadConfig` rows, `hubgeom.BoardSettingKeys`, `readHubSettings`, both `hubgeom` beammodes integration fixtures, the `dobbyengine/doc.go` key paragraph and `docs/overview.md`.
   - No other doc lists the beam keys for these two. The only docs that mention `halt_chase_min` are `contracts/orchrole/role-autonomy.md` and a research doc, which are about the orch.
   - The template comments name every key in full (PATTERN-config-key-names).
   - The `hubgeom` warning no longer names `hub_max_runs`, so it names no key at all; that passes the rule.
2. **`HubSettings.IntakeIntervalMin` / `TriageWaitH`, the Intake row and `AutonomyFullText`** (`boardengine`, `hubgeom`)
   - Covered: `hubSettingsTable` and its doc comment, `boardengine/doc.go`, `docs/overview.md` line 522, the `hubgeom` autonomy text map, and both `hubgeom` test fixtures.
   - The only places that describe the table's rows are these, and all were updated.
3. **`intakeagent.ReadReport`, and `Conclude` rewritten over it**
   - `Conclude`'s outward behaviour is unchanged: an absent report still gives found true, an empty report and done false.
   - Its only non-test caller is now `dobbyengine/intake.go`, and `intakeagent/doc.go` was updated.
   - The board notes `dead-intakeagent-conclude` and `dead-intakeagent-deadline` (E8, E9) are now outdated, since the dobby calls both. That is board work, not the diff's.
4. **`IntakeShuttle` moved from `boardcli` to `battencli`**
   - The `battencli/dobbywire.go` header was updated, and the `boardcli` caller and its imports changed with it.
   - The `boardcli/intakestart.go` file header was not updated (finding 2).
5. **`hubgeom.IntakeReportDir` and the new `Geometry.IntakeRecord` / `IntakeReports`**
   - Covered: `DobbyGeometry` and its doc, and `boardcli`'s `resolveIntakeGeometry`.
   - `retrocli` uses only `IntakeRecordPath`, which did not change.
6. **The report format `readIntakeOutcomes` parses**
   - Checked against `contracts/stencils/beam/beam-template-intake.md` step 6: one line per issue, with the number, then the slug, the note folded into, `closed` or `failed`, then details, and a last line `done`.
   - The parser matches that format. The stencil already says the dobby may start the agent, and the diff leaves it unchanged.
7. **The `[dobby intake]` and `[dobby triage]` lines reaching the orch**
   - `contracts/orchrole/role-intake.md` already describes the `[dobby intake]` line.
   - `[dobby triage]` appears in no orch contract, and the "Only these reach you" list in `orch-role.md` §Notices does not name it.
   - Board entry T10 `hub-event-writers` ("the orch triages bug notes under full autonomy") owns the orch's handling and runs after this task. So this is a planned sequence, not a gap the diff leaves; no finding.
8. **The new `State.Intake` / `State.Triage` fields**
   - They use `omitzero`/`omitempty` and go through `UpdateState`, so PATTERN-tolerant-records holds. Nothing else reads them.
9. **The `dobbyengine` seam import allowlist**
   - `intakeagent` was added to it. `battencli` and `boardcli` have no import allowlist test.
10. **Commit messages**
    - The range's three commits carry no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed: no assertion was loosened and no bug was fixed.
    - The diff touches no `PATTERN.md` or `pattern/` file, and the directive declares no PATTERN change.

**Findings**

1. **LOW · consistency** — `internal/beamcli/dobbyintake.go:24`
   - Summary: the diff declares one more `bugLabel = "bug"` for the board's bug type label, while an exported `gateslot.BugLabel` already exists. PATTERN-code-conventions §Named constants says such a name is declared once and referenced everywhere.
   - Evidence: `internal/gateslot/redfirst.go:24` `const BugLabel = "bug"`. Other copies are existing debt: `selfreportengine/selfreport.go:32`, `reportengine/landings.go:54`, `adoptcli/fixloop.go:43`, `loomcli/drivewiring.go:177`.
   - Fix: reference the existing exported constant, or the board's own type-label constant if one exists, instead of adding another.
2. **LOW · consistency** — `internal/boardcli/intakestart.go:3`
   - Summary: the file header still says the file "also says which shuttle the agent runs through". The builder moved to `battencli.IntakeShuttle`, and the file now only calls it (line 150).
   - Evidence: the 004 diff removes `newIntakeShuttle`; the file header at lines 1–3 is unchanged.
   - Fix: drop that sentence from the header.
3. **NIT · consistency** — `internal/dobbyengine/intake.go:29`
   - Summary: `intakeStartVerb = "lym board intake start"` is another copy of a command name that `boardcli` still writes as a literal (help Example at `internal/boardcli/intake.go:199`, refusal at `intakestart.go:191`). The PATTERN-code-conventions named-constant rule asks for one declaration.
   - Evidence: the grep results for `lym board intake start`.
   - Fix: share one exported constant where both packages can import it, such as `intakeagent`, and use it in the `boardcli` refusal.

**Tool calls**

1. Grep of docs, constants and import allowlists (`halt_chase_min`, hub settings mentions, `"bug"` constants, the intake start verb): the manifest held no search over the repository's docs and constants.
2. Grep of contracts for the dobby lines, plus the `boardcli/intake.go` help text: the orch contracts, the stencil and the verb help were not in context.
3. `role-intake.md`, contracts mentioning triage, and the intake stencil's location: needed to check the orch's handling of the new lines.
4. `orch-role.md` §Notices and `beam-template-intake.md`: needed the notice list and the report format the parser reads.
5. `lym board list` filtered for triage and intake: needed to tell whether a sibling task owns the orch's triage handling.

I created no throwaway repositories.
