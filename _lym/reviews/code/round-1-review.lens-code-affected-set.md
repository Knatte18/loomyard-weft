```yaml
lens: code-affected-set
outcome: reported
```

Affected-set lens: for each change in the diff, what reads or describes it, and which of those the diff leaves wrong.

**Per change, the set found:**
- **The `off` level is gone (`stopclass.Levels`, `LevelOff`/`AutonomyOff`, the reed buttons, the beamcli toggle).** Every Go caller fails to compile if missed, and the gate is green. The non-Go prose was searched across contracts, docs, pattern, heddle and the glossaries, and no `off` level is left. The tmux recordings are replayed at tier0 by `TestRecordings_Replay` (`internal/testkit/tmuxrec/recordings_test.go:16`). Covered.
- **Rows removed or folded into `note-to-task` (task-from-note, the darn rows, the triage-agent rows, discussion, raddle-proposal, drift-judge, orch-wake).** No shipped md, yaml or json names a removed row; the only hits are unrelated `drift-judge` and `raddle-proposal` names and research docs. Role-triage, board-policy, orch-role, beam-triage-spec and the overview table are updated. Covered.
- **The `lym`, `none` and `setting` verdicts and the forced-key wrappers are gone (`ApplyAutonomy`, `AutonomyForcedSetting`, `Autonomous`, `Report.Level`, `deliversBatchedAt`, `lymActs`, `triageAgentTakes`).** No prose or Go reference is left. Covered.
- **Intake becomes overridable (`intake@full` takes `operator`, `cells.go:150`).** The dobby reads the overrides (`intake.go:85`), but the board's Intake row does not (`boardengine/beammodes.go:384-390`). Not covered: finding 1.
- **`tidy-remove-note` and `note-to-task` are read under cell overrides.** `tidy.go:351` and `triage.go:106` read them, and `autonomyengine/item.go:75` takes the reading. Covered.
- **`drift.judge_ask_parent` now defaults to `true`.** `role-drift-judge.md:6` ("while … is on") still holds. The template comment's per-run example now just repeats the default. Finding 2.
- **The raddle mode becomes parent when `auto_approve` is false.** The raddle agent stencil, the raddleverbs help, the overview and the runprofile template (which sets `auto_approve: false`) all fit. Covered.
- **`wirePiecer` lost its level parameter.** `stallchain_test.go` keeps "AtHalts" in its test name although no level is set now. Finding 3.
- **The triage agent and intake are now gated by rows, not by "full autonomy".** `beam-triage-spec.md` is updated. The triage-agent stencil header, the glossary and the overview still say "under full autonomy". Finding 4.
- **Declared PATTERN change (`PATTERN-autonomy-table`).** The `PATTERN.md` line matches the declared text exactly, and the background says an unread level answers the halts cell. Covered. The undeclared rewording of `PATTERN-cli-cobra` and `PATTERN-bolt-squash` in the overview is forced by the headroom check (`internal/pattern/headroom.go`) and keeps the meaning, so no finding.
- **Commit messages.** No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers. Each removed test assertion pins behaviour the diff removes (halts wake, the non-autonomous judge pass, the forced keys), so nothing is loosened. Covered.

**Findings:**

1. **LOW · design · `internal/boardengine/beammodes.go:384-390`.** The board's Intake row decides "automatic" from `Decide(ActionIntake, Reading{Level, Read: true})` with no cell overrides. Since this diff, `intake@full` takes an operator override (`internal/stopclass/cells.go:150`), and the dobby honours it (`internal/dobbyengine/intake.go:85`). So the board shows automatic intake while no listing runs. Evidence: `beammodes.go:388`, `intake.go:85`.
2. **NIT · consistency · `internal/driftengine/template.yaml` (`judge_ask_parent` line).** The comment's per-run example `{"drift": {"judge_ask_parent": true}}` sets the new default. The run_settings value that changes behaviour is now `false`. Evidence: diff 018, template.yaml hunk.
3. **NIT · consistency · `internal/dobbyengine/stallchain_test.go:18`.** The name `TestStallChain_AtHaltsAStallGoes…` still names halts, but `wirePiecer` no longer takes a level and the test sets none. The name claims a level condition the test does not set. Evidence: `stallchain_test.go:18-47`, diff 016 lines 391-403.
4. **NIT · consistency · stale "under full autonomy" wording.** It remains at `contracts/stencils/beam/beam-template-triage-agent.md:1`, `internal/heddleengine/glossary.md:13,16,17` and `docs/overview.md:1132`. The triage agent and intake start now where the `note-to-task` and `intake` rows, under their cell overrides, give the module the step; an operator override at full stops them. `beam-triage-spec.md` was updated to name the row and these were not. Evidence: grep output for those lines.

**Tool calls:**
1. Grep of contracts, docs, pattern and internal for stale verdict, forced-key and judge wording: the manifest's sweep covered only removed row names and `off`.
2. Read of `role-drift-judge.md` head plus a grep for level-conditioned prose: these docs describe the judge ask and the triage and intake starts, and the manifest lacked them.
3. Grep of the overview's Discussion and judge prose: to check the interview and judge wording the diff did not touch.
4. Read of the `stallchain_test.go` head and the tmuxrec test tiers: to check the stale test name and whether the hand-edited recordings are replayed below the tmux tier.

No throwaway repositories created.
