```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced each change in the diff to D1–D4 and the two Added entries.

**Per change → decision**
- stopclass `autonomy-route` row, the `docs/overview.md` table row, and the `stopclass_test` row: D3. The overview row is forced by the new table row.
- `internal/autonomyengine` (module, item, mailbox, relay, forward, paths, tick, doc) and its tests: D1, D2 and D4. `lymdirs.AutonomyDirName` and the `PATTERN-lym-files` line: D4, forced.
- `contracts/stencils/autonomy/*` and the `stencils.go` registry: D4.
- `orchroute/runpost.go`, `doc.go` and the integration test: D3.
- `creelengine` fallback.go, `SettleUnanswered`, `isOpenQuestion`, Fallback and Marked fields, `MarkHeld`, `FallbackAfter`, server verbs and sweep: D3.
- The move of `Forward`, `Log`, `LogEntry` and `LogFilter` into `forward.go` and `log.go`: forced by the file-length ratchet (`cmd/lym/filelength_test.go` lowers `verbs.go` and drops `fold.go`). I count this as forced, though no card names it.
- `creelcli` `parentreceiver.go`, `GoClient` Ask, Reply, SettleUnanswered and MarkHeld, and `daemonOptions`: D3.
- `orchcli` `NotifyFrom` and `NotifyAsker` gain a `run` argument, `PostAsProgram` and `postNotice` reroute, and the callers in `burlercli`, `loomcli`, `webstercli`, `reedcli` and `adoptcli`: D3. `adoptcli`'s `runOfSubject` and the `holdcheck.go` change to `NotifyRunFrom` with `PostTags.Run`: D3.
- `dobbyengine` `QuestionChaseID`, the `chaseLine` format and its test: D3 (chase line for a forwarded question). The doc and comment edits on the Post seams are forced by D1.
- `beamcli/dobbyautonomy.go`, the seam wiring, `deps.Tick` for beams, and the `PostTags{Run: run}` change on the RunWatch and KnockOff posts: D1 and D3.
- The move of `hubPushSummary`, `refusedPushWayForward` and `recordNamesTarget` into `dobbypushsummary.go`: forced by the `dobbydeps.go` ratchet.
- `export_test.go`, the reexec test change, and the removed beam-Tick-nil assertions (covered by the `Loosened-Check:` trailers): forced by D1.

**Per decision → changes**
- D1: autonomyengine, beamcli wiring, dobbyengine doc edits. Built, with the gap in F2.
- D2: `autonomyengine.Sender`, `ProgramName`, and the mailbox read each tick. Built.
- D3: all changes above except the autonomyengine ones. Built.
- D4: forward file, stencils, relay record, `lymdirs`. Built.
- Added "dobby acceptance test lives in beamcli": built in `dobbynoticestamp_integration_test.go`.
- Added "autonomyengine module test at tier0": built (`tiergate.Require(t, 0)` in `module_test.go`).

**Findings**

F1. LOW, class scope. Unrequested edits to the `lym creel post` help text.
- Location: `internal/creelcli/cli.go` (diff hunks at about lines 354 to 377).
- The diff deletes the "--wait-reply marks it too" clause, the "The relay takes a post only from an orch whose slack button is on." sentence, and the `lym creel post --reply 12 "done"` example.
- None of D1–D4 asks for any of this, and the ratchet does not force it: `cli.go` is not in `fileLengthRatchet`.
- Evidence: `011-internal-creelcli.diff`, hunks `@@ -375,12 +354,12 @@` and `@@ -399,7 +377,7 @@`.

F2. LOW, class scope. Dobby posting seams outside the hand-off.
- Location: `internal/dobbyengine/waitreminder.go:34` (`Post`) and `internal/dobbyengine/catchup.go:46` (`NoticeDetachOnce`).
- D1 says "Each Post seam the dobby has to the orch hands its line to the module" and lists landing, piecer and triage-agent lines.
- The wiring in `dobbydeps.go` hands on RunNotices, Notice, GateHolds, RunWatch, Report, KnockOff.Orch, Triage.Post and Intake.Post. It does not touch the wait-reminder `Post` or the catch-up notice post.
- I could not tell from the diff or the one grep whether these two seams post to the orch, nor whether the piecer and triage-agent hand-ons run through `Deps.Notice`. Unverified.
- The fixer should check these seams and either hand them to the module or confirm they do not post to the orch.

Tool calls (1 of 6):
1. `grep` over `internal/dobbyengine/*.go` for Post, Notice and Orch seam fields, to see whether any orch-posting seam was left out of the hand-off. The diff shows only the seams it changes.

No throwaway repositories were created.
