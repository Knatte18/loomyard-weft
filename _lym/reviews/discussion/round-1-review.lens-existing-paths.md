```yaml
lens: existing-paths
outcome: reported
```

Task: existing-paths lens over the decision record, read-only.

## Paths traced

**D1 / D10: levels and stored values**
- `stopclass.ReadStampedLevel`, for the tick level and stamps: survives.
- `sheddriver.level()`, `hubgeom.Autonomy` and `triageNotes`, which fall back to `off`: survive, since D1 makes an unread level answer `halts`.
- Hub file rename through `rewriteHubFile`: survives.
- `RenameRunSettingsValues` and `RenameWorktreeValues`, on every walk: survive.
- Local-layer carry, `carryAutonomyLevels`: **breaks** (F4).
- `beam.autonomy_cells` in beams' tracked `beam.yaml`: **breaks** (F1).
- Dropping `drift.judge_ask_parent: false`: **breaks** (F5).
- `stripStamp`, which matches only `stopclass.Levels()`: **breaks** for an older binary's `; autonomy: off` (F11).

**D2 / D3: run machinery**
- `RuleBudget`, the Bouncer's spent-budget rule, `ExtraRoundOpen`, `landingRerunDue`, the nudge and the piecer: survive.
- `stopclass.Settle` callers, `hubview` `haltKind` included: survive.
- `chaseStall`'s knock-off post: **breaks** (F6).
- `deliversBatchedAt` over the template's default classes: **breaks** (F7).
- `driftengine.ApplyAutonomy`, for `JudgeInteractive` and `Autonomous`: **breaks** (F8).

**D5: run relay**
- `orchroute` with no fresh relay tick: survives, and the post goes to the orch.
- Creel's `FallbackAfter`: survives, as the record names it.
- Open originals and forwards held by `AUTONOMY`: **breaks** (F2).
- An older `orchroute` reading the old tick path: survives only if the module writes no `tick.json` there (noted in F2).

**D6 / D7 / D8: module**
- `postTriage` marking notes as seen: **breaks** (F9).
- `sweepStep`, `startTriageAgent`, `concludeTriageAgent` and the board's triage guard: **break** (F3).
- `listIntake` memory against `lym board intake start`: **breaks** (F10).
- Caller identity of `lym` children: **breaks** (F12).
- `concludeIntake` and `settleTidy`, which keep retrying until the post succeeds: survive.

## Findings

**F1 — BLOCKING, design — `decision-record.md` D10, the fold of `beam.autonomy_cells`**
- Summary: the fold never reaches the `beam.yaml` of a beam, so an operator's restriction there is lost and the module takes the step.
- `LookupAutonomyCells` reads each beam's tracked `beam.yaml` as well as the Bolt file (`internal/dobbyengine/autonomycells.go`).
- A `Reinterpretation.Rewrite` returns only the hub base file's bytes (`internal/configreg/configreg.go:117-120`; `internal/hubreconcile/reinterpret.go`, `applyReinterpretations`).
- The per-worktree step, `RenameWorktreeValues`, renames scalar values only and never touches cells (`internal/dobbyengine/reinterpret.go:608`).
- After the upgrade, a beam's `task-from-note@full: operator` names no cell. `readFile` puts it in `Refused` and the shipped verdict applies, so `note-to-task@full` reads `module`.
- `CheckAutonomyCells` then refuses every later `lym config beam` write in that beam.
- Fix: D10 states that the walk folds cells in each worktree's tracked `beam.yaml` on every walk, commits them with that worktree's reconcile, and says what happens to a leftover removed-row cell. `removedAutonomyRows` is today's way of skipping one.

**F2 — BLOCKING, design — D5, takeover of the relay record**
- Summary: the run relay cannot act on the questions it takes over, because creel binds them to the holder's name.
- A reply, a settle and a mark each require `Holder == sender.Name` (`internal/creelengine/reply.go:82`, `chase.go:328`, `fallback.go:40`). `RELAY` is refused on an original that `AUTONOMY` holds, and `MarkHeld` silently skips it.
- The orch's reply to a forward sent before the upgrade goes to `original.From`, which is `AUTONOMY` (`reply.go:50`). It arrives after the one-time drain, and nobody reads it.
- The fallback sweep then moves the original to the orch, which answered it already. Answers of in-flight answerers are refused the same way.
- The new module shares that directory (D7). If it writes `tick.json` there, an older binary's `orchroute` reads it as fresh and posts to a mailbox nobody drains.
- Fix: D5 has the relay keep a client signed `AUTONOMY` for the taken-over entries until the record holds none. It drains that mailbox every tick until then, and the module writes no `tick.json` at the old path.

**F3 — BLOCKING, design — D8, `lym board triage start` and the triage record**
- Summary: the record the dobby must conclude from lacks what the conclusion reads, and an agent in flight at the upgrade is orphaned.
- `boardengine.TriageRecord` exists already and holds only `Strand`, `Listing` and `Releases` (`internal/boardengine/triageguard.go:20-27`).
- The conclusion reads `StrandGUID`, `Level`, `New`, `Due`, `Dir`, `Started`, `Deadline`, `HandOn`, `Sweep` and `Waits` from the dobby's state (`internal/dobbyengine/triageagent.go`, `TriageAgentState`, `markTriageListed`, `triageHandOnLine`).
- D8 drops that state and names only the strand and the notes. `Sweep` decides between `SweptAt` and `Seen`, and `Waits` cannot be read again once the notes are tasks.
- The verb is handed "the line's notes", with no new, due or sweep mark.
- An agent the old build started has a state entry the new dobby drops and a record without a deadline or directory, so nothing concludes it.
- Fix: D8 names what the record and the verb's payload carry, and how a `triage_agent` entry left in the state record is carried over.

**F4 — MEDIUM, design — D10, "on every walk, as the earlier level renames are carried"**
- Summary: the claim is false for local layers.
- `carryAutonomyLevels` runs once per machine behind a marker (`internal/hubreconcile/reinterpret.go:201-205`).
- `carryAutonomyRenames` skips the prime's local file (`internal/dobbyengine/reinterpret.go`, the `worktree.Main` continue) and only flags it.
- A later `off` in a local layer is therefore not caught, and an `off` in the prime's local file stays and is refused.
- Fix: D10 states that this rename runs unmarked on each walk, and says what happens to the prime's local file.

**F5 — MEDIUM, design — D10, dropping `drift.judge_ask_parent: false`**
- Summary: no existing mechanism does this, and the nearest one would delete a later deliberate setting.
- The key is in the drift module's file, but D10 registers the reinterpretation for beam and profiles only. `Rewrite` sees one module's base file.
- Entries' `run_settings` are rewritten only by `carryMovedRunSettings`, on every walk with no marker (`internal/hubreconcile/walk.go:557-572`).
- D2 makes `false` a live choice at both levels, so an unmarked drop there would erase it on every walk.
- Fix: D10 registers a reinterpretation on the drift module, and states that the drop in worktree layers and `run_settings` runs once, behind a marker.

**F6 — MEDIUM, design — D2, `knock-off`**
- Summary: the premise that `SlackReach` "gates today's post at `full`" is false.
- `chaseStall` posts whenever the row reads `lym`. `Reach()` is read after the post, only to set `OrchSentAt` (`internal/dobbyengine/knockoff.go:660-673`).
- With the button off, today's code still records the post and sends the line to the orch. Under D2's gate no post is made, so `PostedAt` stays zero and the orch loses that line.
- `role-chases.md` and the orch role's Knock-offs section rely on the line.
- Fix: D2 either keeps the post ungated, or states the gate as new and keeps the orch's line when the button is off.

**F7 — MEDIUM, design — D2, "a hub that sets none of them sees no change"**
- Summary: false for `orch-wake` at `halts`.
- The row reads `orch` at `halts` today, so every class wakes the orch at once.
- The template default is `orch_wake_batched: "landing,lym-settle"` (`internal/dobbyengine/template.yaml:21`), and `deliversBatchedAt` batches what it lists. Landings at `halts` therefore move to the batched report on a hub that sets nothing.
- Fix: D2 states this change and D10's notice names it, or the default is changed.

**F8 — MEDIUM, design — D2, `drift-judge`**
- Summary: two behaviours the row drives are left unstated.
- `ApplyAutonomy` also forces `judge_interactive` off (`internal/driftengine/config.go:120-125`). With the row gone, a layer holding `true` opens an operator session at `full`. D10's notice covers only the other two keys.
- `cfg.Autonomous` decides whether an ask that ends unanswered halts the run with the rulings unstored, and whether a resume asks again (`internal/driftengine/verify.go:828, 871`). The template text for `judge_ask_parent` says an unanswered deadline leaves the rulings as written.
- Fix: D2 says what `drift.judge_interactive` does at both levels and which unanswered-ask rule core keeps. D10's notice also names `judge_interactive: true`.

**F9 — MEDIUM, design — D7 and D6, a handed triage line**
- Summary: the dobby's memory is written when the hand-over succeeds, and the record does not say who marks the notes afterwards.
- `postTriage` adds the notes to `Seen` and `DueListed` as soon as `Triage.Post` returns nil (`internal/dobbyengine/triage.go`, `postTriage`).
- If a hand-over counts as posted, a line D6 drops because an agent already runs leaves its notes marked, and they return only at `beam.triage_wait_h`. "The dobby lines the notes again when due" then fails.
- If it does not count, a line the module mails the orch, on an `operator` cell or a failed verb, is never marked. The dobby lines it again on later ticks.
- Fix: D7 has the hand-over return one of three outcomes, started, mailed or dropped, and the dobby marks the notes on the first two only.

**F10 — MEDIUM, design — D7 and D8, intake**
- Summary: replacing the dobby's timed step with the verb loses three things that step does.
- `listIntake` leaves out issues a past agent reported `failed`, through `s.Intake.Failed`. `intakeStart` has no such filter (`internal/boardcli/intakestart.go:119-139`), so one failing issue starts an agent every interval.
- `reportWaiting` posts issues that wait for vetting when no trusted issue is open. The verb only prints them and starts nothing, so the orch is never told.
- A listing that starts no agent sets `Triage.LineOwed` (`internal/dobbyengine/intake.go:87-93`), and nothing does so after the change.
- Fix: D8 says how the failed and waiting memories reach the verb, that the module mails the printed `waiting` issues once each, and what sets the owed line.

**F11 — LOW, consistency — D10, stored stamps**
- Summary: a line stamped `; autonomy: off` by an older binary is no longer stripped.
- `stripStamp` matches only `stopclass.Levels()` (`internal/autonomyengine/forward.go:117-122`).
- Fix: name this read beside `ReadStampedLevel` in D10.

**F12 — MEDIUM, design — D6, "a verb's own refusals bind it as they bind an agent"**
- Summary: false for a child process of the dobby.
- The board and the event record identify a caller by `LYM_STRAND_NAME`. An empty name is the operator (`internal/boardengine/taskguard.go`, `isOperatorOrOrchSession`; `internal/hubevents/event.go`, `ActorFromEnv`).
- `spawnDetached` sets no environment for the dobby (`internal/dobbyengine/start.go:309-326`), so its children carry no name or that of the session that started it. A module removal is therefore recorded as the operator's or the orch's, under that caller's rights.
- Today's module avoids this in-process, by setting `cfg.StrandName = sender` (`internal/beamcli/dobbyautonomy.go`, `moduleBoard`).
- Fix: D6 states the name the module's children carry and how the board judges it, and corrects the bound.

## Tool calls (6)
1. `creelengine` settle, mark and reply code and the `creelcli` client: the context held only the module's side of these calls.
2. `driftengine/verify.go` and `slackProgramPost`: the context held the flag and the seam, not what they do.
3. `hubevents.ActorFromEnv`, the intake `Starter` uses and `StrandNameEnv` uses: caller identity of child verbs was not shown.
4. Readers of `TriageRecord` and `TriageAgent`, with `endTriageAgent` and `markTriageListed`: the context cut off before them.
5. `repliedMessageLocked` and the fallback sweep: needed to confirm the holder check.
6. The dobby's `spawnDetached` environment: not in context.

No throwaway repository was created.
