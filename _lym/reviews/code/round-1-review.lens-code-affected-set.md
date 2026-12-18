```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: for each output, key, message, file shape or behaviour the diff changes, find who reads or describes it, and report each member the diff leaves wrong.

**Affected set per change**

- **Triage lines go to the module, which mails `nearestLiveOrch`.** Readers:
  - `docs/overview.md:1168`: not covered, still says "A line never walks up to an ancestor orch".
  - `internal/beamcli/doc.go:39`: not covered, says the same.
  - The PATTERN-run-relay background: covered at line 21.
  - The summary: covered, it names the change.
- **The triage start moves from the dobby's `TriageAgentDeps.Start` to the module.** Readers:
  - `internal/beamcli/dobbyagents.go` header: covered.
  - `internal/beamcli/doc.go:41-42`: not covered, still says the triage seams start the agent and run `lym board triage start` as a child.
  - The dobbyengine doc: covered.
  - The overview: covered.
  - The glossary triage agent line: covered.
- **The dobby's timed intake moves to the module timer, and its waiting-only line becomes the module's `[autonomy]` mail.** Readers:
  - `contracts/orchrole/role-intake.md:23-24`: not covered, still says the dobby's `[dobby intake]` line is the one report, "or when a listing finds only issues that wait for the operator's vetting".
  - `contracts/stencils/beam/beam-template-intake.md:1`: not covered, its header comment still says "`lym board intake start` or the dobby starts".
  - `contracts/stencils/autonomy/autonomy-kind-intake.md`: covered.
  - The glossary intake agent line: covered.
  - The overview: covered.
  - The stopclass `intake` row text: covered, still accurate.
- **The dobby no longer records `KindIntakeStart` and no longer starts with `intakeagent.StarterDobby`.** Readers:
  - `internal/hubevents/event.go:50` and `importance.go:22`: not covered. The kind stays declared, and my search found no remaining emitter in `internal/`.
  - `internal/intakeagent/agent.go:29-30` and `record.go:29`: not covered. `StarterDobby` is still declared and documented as a starter, and my search found no remaining user.
- **The `lym board intake start` payload and the `left_out` output.**
  - The verb's own help: covered.
  - `payload_test`: covered.
  - The boardcli doc: covered.
  - `role-intake.md:16`: covered. It runs the verb bare, and the payload is optional.
- **The board-tidy agent stops removing notes, and its report gains `## Removals`.**
  - The tidy stencil: covered.
  - `TidyPrompt`: covered.
  - The `orch-role.md` tidy rule: covered.
  - The overview: covered.
  - The stopclass `tidy-remove-note` row text ("remove a note the board-tidy agent reports as done"): covered, still accurate.
  - The `autonomy-kind-tidy` stencil: covered.
  - The PATTERN-test-speed upkeep mentions: unaffected.
- **The `{{.reach}}` marker in both verdict stencils.** Users are the `relayengine` and `autonomyengine` fills, both covered. The comment in `autonomy-verdict-operator.md` calls it "required non-empty", but both fill it as optional. It is filled whenever the operator frame is used, so this is not a defect.
- **`agentname.ProgramAutonomy` and `checkModuleWrite`.**
  - The boardengine doc: covered.
  - The PATTERN-autonomy-module background: covered.
  - The `taskguard` tests: covered.
- **`State.Intake` removed.** The record is tolerant JSON (PATTERN-tolerant-records), so this is covered. The summary names the memory loss on upgrade.
- **Declared PATTERN changes:** the directive declares none, so nothing to check.
- **Commit trailers:** the range has none, and the summary names no Pattern-Departure that needs one. Nothing to raise.

**Findings**

1. **MEDIUM, consistency.** `docs/overview.md:1168`: says "A line never walks up to an ancestor orch: it fails while the dobby's own orch is not live". While the module runs, triage lines are mailed to the nearest live orch up the beam chain. Evidence: `internal/beamcli/dobbyautonomy.go`, where `Orch: nearestLiveOrch(worktree, sender)`, and the summary's "Behaviour to know about".
2. **MEDIUM, consistency.** `internal/beamcli/doc.go:39-42`: the package doc still says the triage post never walks up to an ancestor orch. It also says "The triage seams also start the triage agent… They run `lym board triage start` as a child in the dobby's worktree", but the diff removed `TriageAgentDeps.Start` (`dobbyagents.go`), and the module now starts the agent.
3. **MEDIUM, consistency.** `contracts/orchrole/role-intake.md:23-24`: the role text says the dobby's `[dobby intake]` line is the one report, including "when a listing finds only issues that wait for the operator's vetting". That listing line is now the module's `[autonomy]` mail ("the intake timer started no agent; …", `internal/autonomyengine/intake.go` waitingLine). At `full` the conclusion line also arrives as module mail. D11 asks role files to name the module's mail beside the relay's.
4. **LOW, consistency.** `contracts/stencils/beam/beam-template-intake.md:1`: the header comment still says the prompt is started by "`lym board intake start` or the dobby". The dobby no longer starts the intake agent; `startIntake` was removed from `internal/dobbyengine/intake.go`.
5. **LOW, design.** `internal/hubevents/event.go:50` (`KindIntakeStart`) and `internal/intakeagent/agent.go:29-30` (`StarterDobby`): the diff removed the only writer of each (`startIntake` in `dobbyengine/intake.go`). Both stay declared, and `StarterDobby` stays documented in `record.go:29`, with no remaining user in production code per my search. The module now records the start as a lym-settle event and starts under the caller name `&lt;shortname&gt;:AUTONOMY`.

**Tool calls**

1. Searched for removed or changed symbols (StarterDobby, KindIntakeStart, AutonomyCells, remove_notes and others), the "ancestor orch" prose, and board-tidy mentions; my context lacked their remaining users.
2. Read `beamcli/doc.go:34-42`, then searched docs and roles for `intake start`, "takes no payload" and intake-timer prose; my context lacked those docs.
3. Read `role-intake.md:20-30`, the `beam-template-intake.md` header, the PATTERN-run-relay mentions, and test uses of StarterDobby and KindIntakeStart; my context lacked those files.

No throwaway repositories were created.
