```yaml
lens: code-scope
outcome: reported
```

**Decisions** (decision record alone — no `_lym/plan`):
- G1 Takes: run-machinery-core's halt classing and whole way forward; board-triage-start-verb's `release-offers` and offers kept by revised.
- G2 Delivers D5 whole: relayengine at every level signed RELAY; routing, fallback, tended mark; takeover of the old record and the AUTONOMY mailbox; removal of old `autonomy/tick.json`.
- G3 Delivers D3 relay steps: hold reason naming the step; one user note per halt; board admission of the relay for a user note only; note-closing command in the knock-off.
- G4 Delivers D6 frame: module runs only at full, read each tick; lym children under unscoped AUTONOMY; own creel client, cache, pinned import set; one step — release offers.
- G5 Delivers D7: once-a-tick call, minute bound, board get of each draft before its mail.
- G6 Delivers: takeover hands Offered/Pending to module cache, converting a pre-board-triage-start-verb entry.
- G7 Delivers: triage/intake/tidy lines still through the relay.
- G8 Delivers D11: role text on relay's mail; glossary lines.
- G9 Exports: relay hand-over/tick/tick record; module per-tick call; `lymdirs.RelayDirName`.
- A1 F25: D8 stands — module offers drafts, releases none itself.
- A2 Operator-only steps at full reach the operator by Slack + user note, run held.
- A3 F13: record wording only, "Change no code rule for this".

**Changes → decision**
- C1 `internal/relayengine` move/rename/RELAY sender (paths.go, relayer.go, renamed files) → G2, G9.
- C2 `relayengine/takeover.go`, `mailbox.go`/`relay.go` AUTONOMY-mailbox reads, `prune.go` old answerers dir → G2, G6.
- C3 `relayengine/usernote.go`, `held.go` (Halt/Step/NoteOwed, payNote) → G3, A2.
- C4 `boardengine/taskguard.go` `checkRelayWrite`, `board.go` hook, `doc.go`, `taskguard_test.go` rows → G3.
- C5 `agentname.ProgramRelay` → G2/G3 (forced: board guard and relay both read it).
- C6 `dobbyengine/chaseline.go` `OperatorStepNote`/`CloseOperatorStepNote`, `operatorStepWay`, knockoff_test row → G3, A2.
- C7 dobbyengine comment renames (doc.go, config.go, gatehold, intake, knockoff, loop, reportflush, runnotice, runwatch, triage) → forced by C1.
- C8 `autonomyengine` rebuild (module.go, paths.go, forward.go, release.go, doc.go, imports_test.go, export_test.go, release_test.go, removed module_quiet_test) → G4, G5, G6, A1.
- C9 `boardengine/releaseplan.go` `PlanReleases` moved + `boardcli/releaseoffers.go`, doc.go → forced by G4's import pin (module may not import board).
- C10 `stopclass.RunsModule` → G4 (level read in stopclass).
- C11 beamcli wiring (`dobbyrelay.go`, `dobbyautonomy.go`, `dobbydeps.go`, `dobbyprime.go`, `lymchild.go` runLymVerbAs, doc.go, dobbyevents.go, two integration tests) → G4, G7, G9.
- C12 `orchroute/runpost.go`+test, `creelcli/daemon.go`/`cli.go`/`doc.go`/`parentreceiver.go`/`cli_test.go`, `orchcli/notify.go`+test → G2 (routing, fallback, tended mark), G9.
- C13 `lymdirs.RelayDirName` + reworded AutonomyDirName → G9.
- C14 `shuttleparity/producers_test.go` → forced by C1 (named in Code facts).
- C15 `contracts/orchrole/*`, `contracts/specs/beam-triage-spec.md`, `heddleengine/board-policy.md`, `glossary*.md` → G8, A2.
- C16 `contracts/stencils/autonomy/*` comments, `beamsetting` comment, `orchengine/doc.go` → forced by C1.
- C17 `docs/overview.md` → forced by C1/C8/C3.
- C18 `PATTERN.md` + `pattern/` autonomy-module, run-relay, lym-files → declared PATTERN changes, G2/G4.
- C19 `PATTERN.md` + `pattern/` trims of `PATTERN-code-conventions`, `PATTERN-fabric-core`, `PATTERN-run-fsm`, `PATTERN-hub-events` (commit 8e72ea30e) → **none** (headroom gate `internal/pattern/check.go:19` forces a byte cut, not the removal of rule clauses) — F1.

**Decisions → changes**
- G1: consumed by C3/C6 (use `dobbyengine.OperatorStep`, `RefusalOperatorApproval` present at base) and C9.
- G2: C1, C2, C12 — partial, see F3.
- G3: C3, C4, C6 — partial on runproc, see F2.
- G4: C8, C10, C11 — partial on runproc, see F2.
- G5: C8 (`planInterval`, `isDraftTask`).
- G6: C2, C8 (`TakeOverOffers`, `isUnread`).
- G7: C11 (`handLeveledLine` to relay for triage and intake).
- G8: C15.
- G9: C1, C8, C11, C12, C13.
- A1: C8 (offers only; release_test asserts drafts stay draft).
- A2: C3, C6, C15.
- A3: none to build; no code rule changed — correct.

**Findings**

**F1 — MEDIUM — scope** — `PATTERN.md` lines 5, 18, 27, 36; `pattern/PATTERN-code-conventions.md:3`, `PATTERN-fabric-core.md:3`, `PATTERN-run-fsm.md:4`, `PATTERN-hub-events.md:3`.
Summary: commit 8e72ea30e drops binding clauses from four PATTERN entries the directive does not declare ("a branch lym owns in its records namespace is one named constant in fabric"; "seams speak fabric's vocabulary"; "a background pusher bringing every commit to origin in order"; "from each verb's choke point and dobby; … lines merge by id on replay and drop past `report.event_retention_days`"). Neither the record nor the board entry licenses these, and no `Pattern-Departure:` trailer explains them; the headroom gate forces a size cut, not these rules' loss.
Evidence: `git show --stat 8e72ea30e` (message "fix: bring PATTERN.md back under its headroom line"); 034-pattern.diff hunks; `internal/pattern/check.go:18-19`.
Fix: restore the four clauses and find the bytes without changing any rule's meaning, or defer to the run's parent for a ruling on which entries to cut.

**F2 — MEDIUM — scope** — `internal/beamcli/lymchild.go:880-895` (`runLymVerbAs`), `dobbyrelay.go:504-506`, `dobbyautonomy.go:401-403`.
Summary: D3 ("The run relay runs both verbs as children through `selfexec.LymBinary` and `internal/runproc`") and D6 ("through `selfexec.LymBinary` and `internal/runproc`") ask for runproc; the relay's and module's lym children run via `selfexec.LymBinary` + `exec.CommandContext` with no `internal/runproc` registration. The change description states this as the writer's own design decision ("They are not registered in `internal/runproc`"), with no ruling or trailer.
Evidence: lymchild.go diff; summary.md "Design decisions"; decision record D3, D6.
Fix: register each child via `runproc` (e.g. `runproc.ChildRecord` under the dobby's owner), or leave the code and defer to the run's parent for a ruling.

**F3 — MEDIUM — scope** — `internal/relayengine/takeover.go#takeOver` (the `if !found { return nil }` before `own.ReadTakenOver = true`).
Summary: D5: "It reads the `AUTONOMY` mailbox once at the takeover, even when the taken-over record holds no entry". `ReadTakenOver` is set only when the old `relay.json` exists, so on a worktree whose old module never wrote a relay record, a run post already waiting in the AUTONOMY mailbox is never read (`readTakenOverMailbox` returns at once on `!record.ReadTakenOver && !record.holdsTakenOver()`).
Evidence: takeover.go (`found` check, then `own.ReadTakenOver = true` inside the update); mailbox.go `readTakenOverMailbox`.
Fix: mark the one takeover read even when no old record is found (e.g. a takeover-done flag in the relay's own record), so the AUTONOMY mailbox is read once at the first tick in every case.

Tool calls (1):
1. grep `internal/pattern` for "headroom", the range's commit trailers, and whether `_lym/plan` exists — the context lacked whether the PATTERN trims were gate-forced, whether a trailer explained them, and which answer-key form applies.

No throwaway repositories created.
