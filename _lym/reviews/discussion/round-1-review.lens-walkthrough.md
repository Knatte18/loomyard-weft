```yaml
lens: walkthrough
outcome: reported
```

My task: walk each decision's mechanism end to end (lens: walkthrough).

**Decisions walked**
- D1, a level that does not read: met. The `halts` cell answers.
- D2, hub at `halts` with `drift.judge_interactive: true`: not met (W7). Standing gate stall with the slack button off: not met (W8). Clean round past its budget: met.
- D3, held round at the hard cap after its grant: met, through `ExtraRoundOpen` closing on the grant and D3's hand-on rule.
- D4, triage line the agent escalates at `full`: not met (W9). Release bound: see W2.
- D5, question forwarded before the upgrade and answered after it: not met (W1).
- D6, releasable draft at `full`: not met (W6).
- D7, line handed over, then dropped, refused or put to the operator: not met (W3). Hourly intake: not met (W4).
- D8, triage line: not met (W2, W3). Tidy report: not met (W10). Intake: not met (W4).
- D9, idle stall at `halts`: the stated end state is not reached on this base (W11).
- D10, beam worktree's cell override: not met (W5). `drift.judge_ask_parent: false` in a layer: not met (W5). `task-from-note@halts: orch`: not met (W12). Hub file at `off`, `false` value, stored stamp: met.
- D11 (toggle, scan) and D12: met.

**Findings**

**W1. BLOCKING, design, `decision-record.md` D5.** An orch answer that arrives after the upgrade is never relayed.
- The old module sent the question's forward signed `AUTONOMY`, so the orch's reply goes to that program's mailbox.
- D5 drains that mailbox once, at the first tick. A reply sent an hour later lands there unread, and the asker waits.
- The relay has taken over the entry and marks the original as tended, so creel's fallback never moves it.
- The relay must read the old mailbox until no taken-over forward remains.
- D5 also does not say which side takes the record's `Offered` and `Pending` maps. If the module starts without them, it offers every standing draft again.
- Evidence: `internal/autonomyengine/mailbox.go` `handleReply`, `markHeld`; `internal/autonomyengine/relay.go` `relayRecord`.

**W2. BLOCKING, design, D8 Triage.** The dobby cannot conclude the agent from the record D8 describes.
- The verb gets "the line's notes", and the record names the strand and those notes.
- The conclusion also needs the new and due marks, the sweep flag, start time, deadline, attempt directory, level, release flag, each note's waits and an owed hand-on.
- `markTriageListed` writes `Seen`, `DueListed` or `SweptAt` from those marks, and the hand-on line needs the level and waits.
- D8 also removes the dobby's own entry, which holds all of this today.
- The verb refuses only while the strand is live. A record whose agent ended but whose hand-on is still owed would be overwritten by the next start, and that hand-on is lost.
- D8 builds the prompt at the worktree's level, while D4 binds the release to the line's level and today's code asks each note's own reading. A project with `release-draft@full: operator` can therefore have its tasks released.
- Evidence: `internal/dobbyengine/triageagent.go:656`, `TriageAgentState`, `concludeTriageAgent`, `postTriageHandOn`; `triage.go` `triageReleases`; `internal/boardengine/triageguard.go` `TriageRecord`.

**W3. MEDIUM, design, D6 and D7.** No step says when a handed line's notes enter the triage memory if no agent starts.
- Today a nil return from the post marks the notes seen, and an error keeps them fresh.
- Under D6 three outcomes start no agent: dropped (already running), verb failed (orch mailed) and verdict `operator` (orch mailed).
- If the hand-over marks them, a dropped line's notes are lost, against D6's "lines the notes again when due".
- If it does not, the failed and `operator` cases mail the orch the same line on each tick.
- A sweep line has the same gap. Today none goes out at `halts`, and its text asks for tasks to be made. D8 sends "the line" to the orch at `halts` without saying whether sweeps now start there.
- Evidence: `internal/dobbyengine/triage.go` `postTriage`, `sweepStep`, `sweepLine`.

**W4. BLOCKING, design, D7 and D8 Intake.** The verb does less than the dobby step it replaces.
- `listIntake` leaves out issues an agent reported failed, names each issue awaiting vetting once, and owes triage a line when nothing started.
- `lym board intake start` filters only issues the board records. One permanently failing issue therefore starts a new agent every interval.
- When only issues awaiting vetting are open, the verb starts nothing and returns them in JSON. D8 mails only a conclusion's line, so the operator is never told.
- Evidence: `internal/dobbyengine/intake.go` `listIntake`, `reportWaiting`; `internal/boardcli/intakestart.go:119-150`.

**W5. BLOCKING, design, D10.** One reinterpretation on the beam and profiles modules cannot reach the files D10 says it rewrites.
- `Rewrite` gets the module's hub base file and returns only that file's bytes. Worktree files are flagged, not rewritten.
- Cell overrides are also read from each beam's own tracked `beam.yaml`. D10's every-walk carry covers the `off` rename in local layers and `run_settings`, not cells there.
- A beam's `task-from-note@full: operator` then names no known row and is read as unset. The module takes the note path the operator had kept.
- The same file then fails `CheckAutonomyCells` on every later config write.
- `drift.judge_ask_parent` lives in `drift.yaml`, which a beam or profiles `Rewrite` never receives.
- Evidence: `internal/configreg/configreg.go:114-128`; `internal/hubreconcile/reinterpret.go` `applyReinterpretations`; `internal/dobbyengine/autonomycells.go` `LookupAutonomyCells`, `checkAutonomyCell`; `reinterpret.go` `RenameWorktreeValues`.

**W6. MEDIUM, design, D6 and D7.** `lym board list` is not shown to carry what "as today's module does" needs.
- Today's plan also reads the raddle store's filed slugs, the label vocabulary, `board.bundled_fixes_project`, the wait graph and full entries for the fingerprint.
- The list output I saw carries no body and no raddle-filed mark, and D6 bars the board import.
- A draft a raddle run filed would then be offered, which today's code rules out.
- The second board read just before mailing also conflicts with "at most once a minute".
- The record must name the verbs that supply these facts.
- Evidence: `internal/autonomyengine/release.go` `offerDrafts`, `offer`, `offerFingerprint`; `lym board list` output.

**W7. MEDIUM, design, D2.** `drift.judge_interactive` is missing from the record.
- At `halts` and `full` the level forces it to false, as well as forcing `judge_ask_parent` on.
- With the branch gone, a layer holding `true` opens an operator session in an unattended run, and D10's notice does not name the key.
- `Config.Autonomous` also makes an unanswered parent ask halt the run instead of letting the rulings stand. The record does not say what decides that afterwards.
- So the claim that a hub setting none of the keys sees no change rests on an unstated replacement.
- Evidence: `internal/driftengine/config.go:120-137`; `verify.go:815-880`; `judge.go:185`.

**W8. MEDIUM, design, D2 `knock-off`.** The premise "the same check that gates today's post at `full`" is false.
- `chaseStall` posts to Slack with no `SlackReach` check. The check only decides whether the line also goes to the orch.
- With the button off today, the post is made and the orch gets the line. With D2's gate, a literal build drops both.
- D2 must say the orch still gets the line where no post goes.
- Evidence: `internal/dobbyengine/knockoff.go:660-683`.

**W9. MEDIUM, design, D4 and D6.** A handed-on triage line gives the orch no authority for the step.
- `task-from-note` reads `orch` at `full` today, so the orch may make the tasks. Its replacement reads `module`.
- D6 says the mail "carries the row and its verdict". The orch then reads `module` on a line it is asked to settle, and D6 defines the orch's mail only for `orch`, `operator` and a failed verb.
- The record must state the instruction a hand-on carries, and whether the orch may still triage a note itself at `full`.
- Evidence: `contracts/orchrole/orch-role.md`, the cell rules; `role-triage.md`, "When you make the tasks"; `internal/autonomyengine/item.go` `instructionOf`.

**W10. MEDIUM, design, D8 Tidy.** The rest of the tidy report reaches no one at `full`.
- Today the dobby posts the report's path at every level. The report also lists scope changes, partly done notes and filed notes.
- D8 has the module read the removal list only. It does not say the orch gets the report, the entries the re-check skipped, or the line for an agent that timed out.
- A report has no single entry, so "the level of the item's entry" does not resolve. A listed note in a project at `halts` would be removed at the worktree's level.
- Evidence: `internal/dobbyengine/tidy.go` `settleTidy`; `contracts/stencils/beam/beam-template-board-tidy.md` step 4.

**W11. MEDIUM, consistency, Acceptance criteria, D2 and D9 flow test.** The test sends an idle stall on to a knock-off, but this base never posts one.
- `chaseStall` returns early for an idle or row-overrun stall, and D2 does not change that. `stall-watch-fixes` does.
- If this run lands first, the criterion cannot pass.
- It should use a gate or dead-driver stall, or be tied to the landing order.
- Evidence: `internal/dobbyengine/knockoff.go:660`; board entry `stall-watch-fixes`, cause 4.

**W12. LOW, design, D10 fold.** Folding `task-from-note@halts: orch` widens what the orch may do.
- That override gives the orch its own triage only. `darn-from-triage`, `darn-from-note` and `motif-from-note` stay `operator` at `halts` and take no override.
- The fold compares only the cells that were set, so `note-to-task@halts` becomes `orch` for the whole path.
- It should count the shipped verdicts of the folded rows too.
- Evidence: `internal/stopclass/cells.go` `AllowedOverrides`; `actions.go`, the folded rows; `contracts/orchrole/role-triage.md:23-25`.

**Tool calls**
- `internal/driftengine/verify.go` and `judge.go`: my context showed `Autonomous` was used there, not what it does.
- `internal/intakeagent/agent.go` and `internal/hubevents/event.go`: the start verb's callee and its handling of a standing record were not read.
- `lym board list --help` and `markTriageListed`: the list's fields and the fields the conclusion needs were not shown.

No throwaway repository was created.
