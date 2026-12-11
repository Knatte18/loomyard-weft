```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. It traces each hunk of the diff to the goal point that asks for it, and each goal point to the hunks that build it.

**Goal points** (the record has a decision record only; `Added after Discussion` entries: none)
- G-OD1: only the operator sets the level, by hand, and lym never changes it.
- G-OD2: at `full` the orch decides every cell itself and reports where the table says so.
- G-I1: one table, a row per kind of decision, columns `off`, `halts` and `full`; each cell says who decides and whether the orch reports.
- G-I2: the row list (halts and run calls, Discussion approvals, review escalations, task from note, release, queue place, deleting or merging notes, triage, intake, capacity, heddle and other hub config, deploy, adopt, mail to other hubs).
- G-I3: the table lives in one place, and the orch prompt and board-policy point at it.
- G-I4: each "only on the operator's go-ahead" rule names its level.
- G-I5: the orch prompt states the hub's current level.
- G-Seen-race: the "not awaiting" escalation race under Seen.

**Changes → goal points**
- C1 `internal/stopclass/actions.go`, `doc.go`, `stopclass_test.go` (full cells widened, new rows, the `reports` flag and the `orch, reports` cell) → G-OD2, G-I1, G-I2.
  The `KeyMaxRuns` and `KeyGateHost` keys are forced by the capacity row.
- C2 `internal/beamcli/autonomytable.go`, its `cli.go` wiring and `doc.go` (`lym beam autonomy`) → G-I3, and G-I5 as a substitute.
- C3 renderer and overview test moved from `orchengine` to `beamcli`, allowlist entries dropped in `cmd/lym/testonlycode_linux_test.go` → forced by C2.
- C4 `contracts/orchrole` (orch-role section, levelled rules in orch-role, role-beams, role-intake and role-triage) → G-I3, G-I4, G-OD2.
- C5 `internal/heddleengine/board-policy.md`, `plugins/ly/skills/board/SKILL.md` → G-I3, G-I4.
  `internal/boardengine/doc.go` is forced by C1's queue cell.
- C6 `docs/overview.md` (Autonomy prose and the re-rendered block) → G-I1, G-OD1, G-OD2.
- C7 `PATTERN.md`, `pattern/PATTERN-autonomy-table.md`, `pattern/PATTERN-autonomy-module.md` → forced by C2 and C4; the new "no prose restates it" rule traces to G-I3 and G-I4.

**Goal points → changes**
- G-OD1: C6, and the operator verdict kept on `ActionSetAutonomy` (C1).
- G-OD2: C1, C4 and C6; partly met (findings 2 and 5).
- G-I1: C1, C6.
- G-I2: C1; every listed kind has a row.
- G-I3: C2, C4, C5.
- G-I4: C4, C5; partly met (finding 3).
- G-I5: not built as asked; C2 stands in (finding 4).
- G-Seen-race: no change (finding 6).

**Findings**

1. **MEDIUM, scope.** `internal/stopclass/actions.go`, the `ActionSetCapacity` row.
   The new capacity row reads `operator` at `halts` for `beam.max_runs` and `beam.gate_host`.
   Both are per-worktree or per-task beam keys (`internal/beamsetting/beamsetting.go:3`, `internal/beamcli/keynames.go` `maxRunsName`).
   They were covered by `ActionSetOtherKey` ("set any other per-worktree config key or `run_settings` key"), which reads `orch` at `halts`.
   So the diff narrows `halts` for these keys, a change the record does not ask for, since it only widens `full`.
   It also leaves two rows that overlap on the same keys with conflicting `halts` cells.
   Evidence: diff 009, the capacity row and the unchanged set-other-key row; `docs/overview.md` table lines for both rows.
2. **MEDIUM, scope.** `internal/stopclass/actions.go`, the `ActionProfileOrProject` row.
   This row stays `operator` at `full`, though G-OD2 has the orch decide every cell at `full`.
   Only its `beam.autonomy` half is held back by G-OD1.
   Its triage-key half has no ground: the diff makes setting those same triage keys directly `orch, reports` at `full` (`ActionSetTriageKeys`).
   Giving an entry a profile or project that sets them stays the operator's.
   The change description says only autonomy keeps this row operator, so the triage half is an unexplained gap in G-OD2.
   Evidence: diff 009, the `ActionSetTriageKeys` change and the unchanged `ActionProfileOrProject` text naming triage keys; summary.md "Setting `beam.autonomy`, giving an entry a profile or project that sets it … stay the operator's".
3. **MEDIUM, scope.** `internal/boardcli/cli.go:531`.
   G-I4 is left unbuilt in the queue verb's help text, which the orch reads.
   It still says "only the operator, or the orch on the operator's word, orders the queue" with no level, against the `full` cell `orch, reports`.
   The diff levelled the same sentence in `internal/boardengine/doc.go` and `plugins/ly/skills/board/SKILL.md:216` but not here.
   The refusal at `internal/boardengine/queue.go:129` carries the same unlevelled wording.
   `internal/heddleengine/glossary.md:16` has the same gap (LOW): the intake agent opened "by `lym board intake start` on the operator's word".
   Evidence: internal/boardcli/cli.go:531, internal/boardengine/queue.go:129, internal/heddleengine/glossary.md:16.
4. **LOW, scope.** `contracts/orchrole/orch-role.md`, the new "Your level and the autonomy table" section.
   G-I5 asks that the orch prompt state the hub's current level.
   The diff has the prompt point at `lym beam autonomy` instead.
   `PATTERN-autonomy-module` ("the orch's prompt is the same at every level") forbids a level-specific prompt, so the constraint wins.
   But the departure is explained only in summary.md "Design decisions", with no `Pattern-Departure:` trailer on either commit of the range.
   Evidence: `git log` over the range (no trailers); summary.md first design decision; pattern/PATTERN-autonomy-module.md rule.
5. **LOW, decision.** `internal/stopclass/actions.go`, the `ActionAcceptHeld` row (unchanged).
   At `full` the row reads `held`: the run waits, and a knock-off reaches the operator.
   G-OD2 says the orch decides every cell at `full` and never stops to ask.
   The diff neither changes this cell nor explains why it stays, though the overview's new sentence claims the orch decides every action the table gives it.
   The parent should rule whether `held` at `full` stands as a safeguard.
   Evidence: docs/overview.md block row "accept a review round over an open BLOCKING finding … | operator | orch | held |"; decision-record.md Operator decisions.
6. **LOW, decision.** G-Seen-race, the "not awaiting" race under Seen.
   No change builds it.
   The writer's claim alone (summary.md "is outside the table and is filed as its own note") narrows the entry, and no ruling records it.
   The parent should confirm it is out of scope, or file it.
   Evidence: decision-record.md Seen, last paragraph; summary.md last design decision.

Tool calls: none. Throwaway repositories created: none.
