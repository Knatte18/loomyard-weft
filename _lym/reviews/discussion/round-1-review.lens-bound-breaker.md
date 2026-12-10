```yaml
lens: bound-breaker
outcome: reported
```

**Lens: bound-breaker.** I attacked each bound, guard, ordering promise and claim about existing code in the record. Six claims broke and nine held.

Claims attacked:
- D2 bound "only a raddle run turns a Sketch into tasks": **broken** (F1)
- D2 start guard "refuses a raddle run with no stored record": held (`lym board get --record` already errors on a discussed entry whose record file is missing)
- D5 "every filed slug is new … no filed entry shares a slug with the Sketch's runs": held for the Sketch's own runs
- D7 bound "both verbs refuse outside Raddle-Write; approval with no operator input prevented only by the stencil": held as stated
- D7 "Raddle-File files only a proposal whose hash matches … when the key is off": **broken** (F2)
- D7 and D8 "a revised proposal after a return needs a new approval": **broken** (F3)
- D8 "no task or project created after that point and absent from `board_checked` carries a Sketch module label": **broken** (F4)
- D8 "an entry gone from the board has landed" (passes the check, and its `depends_on` is dropped): **broken** (F5)
- D9 "every step skipped when its result is already there, so a retry finishes the steps it missed": **broken** (F6)
- D9 "the run lock admits the done write as a status change": held (`runlock.go:185-193`: `scopeChanged` ignores Status)
- D9 "the run's later status writes skip a done entry": held for `SetRunStatus` (`board.go:199-205`), `MakeSketch` (`sketch.go:74-78`), teardown `settleBoardClaim` and cancel `clearRunClaim`. The last two act only on a run status (`claim.go:76`, `cancelcmd.go:513`).
- D9 bound "Raddle-File writes with no strand name, so the agent's own `lym board` calls stay refused": held (`OpenHub` sets no `StrandName`, `config.go:249-257`; `taskguard.go:20-36`)
- D10 "`lym board raddle` finds a proposal by any slug it filed": **broken**, LOW (F7)
- D11 "a re-invoked or later BeamUp sends none": **broken** for a later pawl run (F8)
- Constraint fact "`NotifyOrchAt` posts nothing without an orch strand": held (`notify.go:68-90`)
- Notes claim "`createSteps` skips each step whose result exists": held for the owner steps read (`create.go:148-178`)

Findings:

**F1 — MEDIUM, design — decision-record.md D2 (Bound).** The bound "only a raddle run turns a Sketch into tasks" can be bypassed in two writes.
- Counterexample: the operator runs `lym board promote <sketch> --recipe raddle`. The entry is now a task, so `IsSketch` is false (`sketch.go:35-37`, kind must be note).
- A second upsert then sets recipe `tapestry` and drops the `sketch` label in the same write.
- D2 refuses only "a write that makes a Sketch a task" and a `sketch` label on a non-raddle task. This write does neither, so it passes, and D3 then seeds the stored record into a tapestry run.
- Fix: state that a task carrying the `sketch` label, or one promoted from a Sketch, may change recipe only by dropping the stored record. Otherwise narrow the bound to what the rule enforces.

**F2 — MEDIUM, design — decision-record.md D7 (Bound) and D8.** The mode is read from the live key `raddle_auto_approve` at each step, never pinned per run. A key change between Raddle-Write and Raddle-File slips the hash guard.
- Counterexample: the key is off and the operator approves hash H. The agent then edits `proposal.yaml`; nothing stops edits after approval before the session ends.
- The key is then set on, through `lym config loom` (worktree layer, not hub-wide). Raddle-File skips the hash match "when the key is off" and files the unapproved edit.
- In the reverse case (on at write, off at file), there is no approval record, so filing refuses with no stated way forward.
- D8's "new session in the run's mode" leaves the same question open.
- Fix: record the mode in the row's state when Raddle-Write starts, and have Raddle-File and every return read that record.

**F3 — MEDIUM, design — decision-record.md D7 and D8 (Stuck return to Raddle-Write).** A stale approval record can end the new session at once.
- The interactive session "ends on the approval record". Shuttle's finish is existence-based (`wait.go:1341-1351` `allOutputFilesExist`).
- After a D8 return, the earlier session's approval file is still on disk. The new session's finish check passes immediately, and Raddle-File files or fails on the old approval.
- D8 promises "the revised proposal needs a new approval", but no step clears or invalidates the old record on return.
- Fix: the return removes the approval record, or the session's done condition names an approval newer than the return.

**F4 — MEDIUM, design — decision-record.md D8, second bullet.** "Created after that point" is judged by the entry's dates, which do not show when an entry became a task.
- A promote keeps the note's Created and Revised dates (`dates.go:21` and `:44-47`, "so a promote keeps the note's dates"), and so does a note upserted to kind task.
- An upsert may also carry Created explicitly (`boardengine/doc.go:151`), and an entry without Created keeps none (`dates.go:23`).
- Counterexample: a month-old note carrying the Sketch's module label, not weighed, is promoted after the passing check. The re-check passes it, though it is a new task on the same packages.
- The same goes for an old unweighed entry that later gains the module label.
- Fix: compare against a snapshot of the board's task and project slugs taken at the passing check, not against Created.

**F5 — MEDIUM, design — decision-record.md D8, first bullet and last line.** "Gone from the board … has landed" is false: removal is not landing.
- `lym board remove` deletes an unlanded entry, and `lym board rename` makes the old slug gone while the work stays pending under the new slug.
- Either way D8 passes the check and Raddle-File drops the `depends_on`. A filed part released by D9 can then start before work it depends on, which still exists under the new slug or was abandoned.
- The record states no bound for what this relaxed guard lets through.
- Fix: treat only an entry pruned as done as landed, which `removedDoneSlugs` already distinguishes (`runlock.go:170-183`). A gone entry without that evidence fails the check and is named.

**F6 — MEDIUM, design — decision-record.md D9 step 3.** On a retry after a crash past the board write, D8's re-check fails on the run's own filing.
- If the step reruns the re-check before it detects that the write is done, the check "every new slug is still free" fails on the slugs it just filed. That goes Stuck to Raddle-Write, the agent revises under fresh slugs, and the parts are filed twice.
- The record never says how step 3 detects that its result is already there (filed slugs present? Sketch done?), nor that this detection precedes the re-check.
- Fix: name the marker, for example the run state records the write, or all filed slugs exist with the Sketch done. State that the skip check runs before D8's re-check.

**F7 — LOW, design — decision-record.md D10 and D14.** A filed slug is not unique across the raddle store.
- D6 checks that a slug is free only on the board. A slug filed by raddle run A that later lands and is pruned can be filed again by raddle run B.
- `lym board raddle <slug>` then matches two proposals, and D14's actual cost by filed part merges both runs.
- Fix: D6 also checks the slug is free in the raddle store, or D10 states which proposal a lookup by slug returns.

**F8 — LOW, design — decision-record.md D11.** "A … later BeamUp sends none" holds only within one pawl run.
- The marker lives in "its pawl run's state". A later pawl run on the same project, for example after `lym batten cancel` and a restart, has fresh state, finds the proposal again and mails the hand-off a second time.
- The record also does not say the marker is written only when `NotifyOrchAt` reports `posted` true (`notify.go:68`). If it is written regardless, a post that found no orch strand yet is marked sent and lost.
- Fix: mark it sent only on `posted`, and either keep the marker where a later run sees it or narrow the claim to a re-invoke.

Tool calls:
1. `boardengine` `StrandName`, `OpenHub`; pairteardown claim callers; `dates.go` `stampDates`. The manifest lacked the board's strand source and date stamping for D9's bound and D8's "created after".
2. pairteardown claim callers; cancelcmd claim write. These are status writers one hop past the manifest, for D9's "status writes skip done".
3. `claim.go` `settleBoardClaim`, `clearRunClaim`: whether those writers act on a done entry.
4. `beamcli/create.go` `createSteps`, shuttle `allOutputFilesExist`: the Notes' skip claim and how a session finishes on output files, for the return and approval path.

I created no throwaway repository.
