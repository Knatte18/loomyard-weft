```yaml
lens: interactions
outcome: reported
```

Task: the `interactions` lens over `decision-record.md`, pairs of its own decisions on shared state. No throwaway repository was created. All `location` values are in `_lym/discussion/decision-record.md`.

## Pairs checked

- D1 × D2 (level set, `Settle` with no level): held.
- D1 × D4 (unread level against `halts` overrides): broken, I13.
- D1 × D10 (`off`/`false` to `halts`, stored stamps): held.
- D1 × D11 (levels in the toggle, view and scan): held.
- D2 × D2 (its rationale against `orch-wake`): broken, I6.
- D2 × D3 (budget, hard cap, accept at the parent): held.
- D2 × D5 (knock-off and hold of one `settle: operator` halt): broken, I7.
- D2 × D9 (stall chain in core): held.
- D2 × D10 (live setting keys against the drop and the notice): broken, I4, I6.
- D2 × Constraints and acceptance (idle stall to knock-off): broken, I8.
- D3 × D4 (the "every stop" rule against the `cancel` and `adopt` cells): broken, I14.
- D3 × D5 (`settle: operator` is not the orch's): held.
- D4 × D6 (an `orch` override at `halts`, module not running): broken, I5.
- D4 × D7 (which lines are module lines): held at `full`; broken under overrides, I5.
- D4 × D8 (release bound, line's level against worktree's level): broken, I2.
- D4 × D10 (folding cells into `note-to-task`): broken, I3.
- D5 × D6 (one program name, directory and record for relay and module): broken, I1, I15.
- D5 × D7 (split of the dobby's lines): broken for the tidy report, I9.
- D6 × D7 (per-tick level against the in-process hand-over): broken, I10.
- D6 × D8 (import set and verbs against release offers): broken, I11.
- D7 × D8, intake (timer removed, verb replaces it): broken, I12.
- D7 × D8, triage (the record against the dobby's triage memory): broken, I10.
- D8 × D12 (who makes tasks): broken, I16.
- D11 × D12 and the PATTERN changes (names and senders): held.

## Findings

**I1 — BLOCKING, design, D5.**
- Summary: the relay takes over the forwarded questions, but their answers still arrive in the `AUTONOMY` mailbox, which it drains only once.
- Case: before the upgrade the module forwards question Q to the orch, signed `AUTONOMY`. The dobby restarts, and the relay takes the entry and drains the mailbox. The orch then replies.
- Creel sends that reply to the original sender, `AUTONOMY`, and neither D5 nor D6 reads that mailbox again.
- The relay also cannot tend or settle Q. `MarkHeld` skips, and `SettleUnanswered` refuses, a message whose holder is another program. So Q falls back to the orch a second time after 5 minutes.
- Any reply the orch sends to the new module's mail has no reader either.
- Fix direction: state which part reads the `AUTONOMY` mailbox for as long as carried entries stand, and under which program name their originals are marked, answered and settled.
- Evidence: `internal/creelengine/reply.go:51`, `internal/creelengine/fallback.go:32-46`, `internal/creelengine/chase.go:318-332`, `internal/autonomyengine/mailbox.go:213`.

**I2 — BLOCKING, design, D4 and D8.**
- Summary: D4 binds the triage agent's release to `release-draft` "at the line's level"; D8 builds the prompt "from the rows at the worktree's level".
- Today the release opens only when the row reads `orch` for every listed note's own chain and cells, and for the bundled-fixes project.
- The prime's dobby also drives notes under root-driven beams. With `release-draft@full: operator` in such a beam's `beam.yaml`, a worktree-level reading opens the release. The triage record's `Releases` then lets the board accept it, against D4's promise that every release stays with the operator.
- Fix direction: D8 keeps today's per-note reading, the bundled-fixes project included, for the prompt and for the record's `Releases`.
- Evidence: `internal/dobbyengine/triage.go:425-435`, `internal/dobbyengine/triageagent.go:243`, `internal/beamcli/dobbytriage.go:84-96`.

**I3 — BLOCKING, design, D10 (with D4).**
- Summary: the fold reaches only the hub file, so an `operator` cell in a beam's own `beam.yaml` is lost and the module takes the step.
- `LookupAutonomyCells` reads each beam's tracked `beam.yaml`. A reinterpretation rewrites only the hub base file, and D10's per-walk carry covers only the level rename.
- After the upgrade, `task-from-note@full: operator` in a beam names no row. It reads as refused, so as unset, and `note-to-task@full` answers `module`. Every later `lym config beam` write over that stack is refused too.
- Only `task-from-note` cells can be folded at all. The other folded rows hold `lym` or `none` verdicts and take no override today.
- Fix direction: carry the cell fold into each walked worktree's tracked file on every walk, and name that in the acceptance test.
- Evidence: `internal/dobbyengine/autonomycells.go:54-71` and `:253-290`, `internal/hubreconcile/reinterpret.go:56-84`, `internal/dobbyengine/reinterpret.go:608-645`, `internal/stopclass/cells.go:144-164`.

**I4 — MEDIUM, design, D10 (with D2).**
- Summary: D2 makes `drift.judge_ask_parent` a live key at both levels, while D10 drops every explicit `false` with no stated once-only guard.
- If the drop rides the per-walk carry, each later binary change deletes a `false` the operator set after the upgrade.
- If it is the once-per-hub reinterpretation, that is registered for `beam` and `profiles`. Its `Rewrite` gets only its own module's file, so it reaches neither `drift.yaml`, the worktree layers nor `run_settings`.
- Fix direction: say which step drops the key in each place, behind which once-only marker.
- Evidence: `internal/configreg/configreg.go:114-128`, `internal/hubreconcile/reinterpret.go:56-84`, `internal/hubreconcile/walk.go:557-600`.

**I5 — MEDIUM, design, D4 (with D6, D7, D8, D10).**
- Summary: D4 allows `orch` on an `operator` cell at `halts`, but nothing acts on it there once the module runs only at `full`.
- `release-draft@halts: orch` works today, because the module runs at every level and offers drafts wherever the cell reads `orch`. D10 keeps the cell and D6 ends the offers.
- `task-from-note@halts: orch` folds to `note-to-task@halts: orch`, while D8 says at `halts` the orch "puts its proposals to the operator".
- `intake@halts: orch` and `tidy-remove-note@halts: orch` become settable with no actor named.
- Fix direction: say what each such cell does at `halts`, or close it in `AllowedOverrides` and have D10 report the drop.
- Evidence: `internal/autonomyengine/release.go:205-216`, `internal/autonomyengine/mailbox.go:33-50`, `internal/stopclass/cells.go:144-154`.

**I6 — MEDIUM, design, D2 (with D10).**
- Summary: "a hub that sets none of them sees no change" is false for `orch-wake`, and one forced drift key goes unmentioned.
- `orch-wake` at `halts` is `orch`, a wake at once. The default of `beam.orch_wake_batched` is `"landing,lym-settle"`, so a hub at `halts` with no key set now gets those classes batched.
- `drift.judge_interactive` is forced off at `halts` and `full` today. D2 ends the forcing without naming the key, so a stored `true` starts waiting on an operator, and D10's notice omits it.
- Fix direction: correct the claim, put both keys in Constraints, and add both to D10's notice.
- Evidence: `internal/stopclass/actions.go` (`ActionOrchWake` row), `internal/dobbyengine/template.yaml:21`, `internal/driftengine/config.go:120-125`.

**I7 — MEDIUM, design, D5 (with D2).**
- Summary: D5 sends an `[operator] held` line for a `settle: operator` halt that core already posts as a knock-off.
- Today such a halt is held and nothing more is posted. The held line goes out only for an escalated held round, the case D3 removes.
- The D5 acceptance criterion repeats the line, so each such halt would reach Slack twice.
- Fix direction: drop the held line from D5 and from its criterion.
- Evidence: `internal/autonomyengine/held.go:75-80` and `:104-127`, `internal/dobbyengine/knockoff.go:400-407`.

**I8 — MEDIUM, consistency, Acceptance criteria D2/D9 (with Scope and Constraints).**
- Summary: the flow test takes an idle stall through to a knock-off, which no decision in this record builds.
- An idle or row-overrun stall is never posted today. That change is `stall-watch-fixes`' work, which Scope puts outside this run, and Constraints allows either landing order.
- The test therefore fails if this run lands first.
- D2 also says `SlackReach` gates today's post. The code posts regardless, and reach only decides whether the orch also gets the line. Gating on it would silence the post while the button is off.
- Fix direction: use a stall kind posted today, such as a gate or driver stall, and restate the reach check as it is.
- Evidence: `internal/dobbyengine/knockoff.go:659-683`.

**I9 — MEDIUM, design, D8 Tidy (with D5 and D7).**
- Summary: at `full` the tidy report goes to the module, which acts only on the removal list, and the rest of the report reaches no one.
- The report also lists amendments, notes filed, and notes changed in scope that were left standing, for the orch to settle.
- D5 excludes lines handed to the module, and D8 sends the report to the orch only at `halts`.
- Fix direction: say the module mails the orch the report's path after the removals, with what it removed and skipped.
- Evidence: `internal/dobbyengine/tidy.go:367-375`, `contracts/stencils/beam/beam-template-board-tidy.md` step 4.

**I10 — MEDIUM, design, D6 and D7 (with D8).**
- Summary: the record does not say when a handed triage line's notes enter the dobby's triage memory, and either reading breaks a path.
- D6 drops a refused start "since the dobby lines the notes again when due". If the hand-over marks the notes seen, as a successful post does today, they return only after `beam.triage_wait_h`, 24 hours by default.
- If it does not, a line the module mails under an `operator` cell is handed over again on every tick.
- D8 also drops the dobby's agent entry. That entry holds the deadline, report directory, new and due marks, sweep flag, waits and owed hand-on, while D8's record names only the strand and notes. An agent in flight across the upgrade has no carry either.
- Fix direction: state the hand-over's outcomes and what each does to the memory, list what the record must hold, and say how an agent in flight is concluded.
- Evidence: `internal/dobbyengine/triage.go:520-552`, `internal/dobbyengine/triageagent.go:107-136` and `:340-365`.

**I11 — MEDIUM, design, D7 (with D6 and D8).**
- Summary: release offers "as today's module does" need facts that `lym board list` does not give.
- Today's plan also reads the raddle store's `Filed` list, the label vocabulary, `board.bundled_fixes_project`, dependency reachability, and full entries for the fingerprint.
- D6 bars the board package. With `lym board list` alone the module would offer drafts a raddle run filed, which today are never offered.
- Fix direction: name the verb that returns the planned offers or each missing fact.
- Evidence: `internal/autonomyengine/release.go:66` and `:179-230`, `internal/boardengine/raddlestore.go:37`, `lym board list --help`.

**I12 — MEDIUM, design, D8 Intake (with D7).**
- Summary: replacing the dobby's timed step with `lym board intake start` drops two things that step does.
- The dobby leaves out issues an earlier agent reported failed. The verb lists every unrecorded issue, so a failing one restarts the agent each interval.
- With only untrusted issues the dobby posts a `waiting for the operator's vetting` line. The verb only prints `waiting` and starts nothing, and D8 mails only a conclusion, so the operator is never told.
- Fix direction: keep both behaviours, in the verb or the module, and name them in D8.
- Evidence: `internal/dobbyengine/intake.go:196-250`, `internal/boardcli/intakestart.go:119-148`.

**I13 — LOW, design, D1 (with D4).**
- Summary: an unread level now gives the orch `queue-move`, `set-other-key` and `set-capacity`.
- All three answer `operator` on an unread level today, and an unread reading holds no overrides, so a stored `operator` cell does not narrow them.
- D1 states neither the widening nor its bound.
- Evidence: `internal/stopclass/actions.go` (the three rows' `unread`), `internal/hubgeom/autonomy.go` (`AutonomyWithRefusal`).

**I14 — LOW, consistency, D3 (with D4).**
- Summary: the rule "the orch settles every stop of a run it parents … at every level" names one exception, `settle: operator`.
- D4 keeps `cancel` and `adopt` with the operator at `halts`, and both are ways to settle a stop.
- Fix direction: add that a step D4 lists keeps its own cell.

**I15 — LOW, design, D5 (with D6).**
- Summary: the old relay record also holds the module's own offer memory, `Offered` and `Pending`, and the record assigns it to neither part.
- If the relay takes the file over, the new module offers every standing draft again after the upgrade.
- Evidence: `internal/autonomyengine/relay.go:62-67`.

**I16 — LOW, consistency, D12 (with D8).**
- Summary: the glossary's `task` line says the triage agent "and the autonomy module" make tasks under full autonomy, while D8 says the module promotes and files nothing.
- D12 does not list that line for change.
- Evidence: `internal/heddleengine/glossary.md:13`.

## Tool calls

1. Grep of `internal/creelengine` for the reply, fallback and tended rules: my context held only the module's side of creel.
2. Grep of the board listing's fields, and `lym board list --help`: my context showed one listing but not which fields it can carry.
3. Read of `reply.go`, `fallback.go` and `SettleUnanswered`, with `lym board raddle --help`: needed to confirm who receives a reply and who may tend a program's mail.
