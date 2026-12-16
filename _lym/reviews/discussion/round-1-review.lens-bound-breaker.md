```yaml
lens: bound-breaker
outcome: reported
```

Task: attack the bounds and existing-code claims of the discussion record (bound-breaker lens).

**Claims attacked**

| Claim | Result |
| --- | --- |
| D1: once the stops are the orch's, `off` and `halts` differ in nothing | broken (F6) |
| D2: the arbiter's budget rules never overlap, "all as at `full` today" | broken (F3) |
| D2: a hub that sets none of the keys sees no change | broken (F5) |
| D2: knock-off uses "the same check that gates today's post" | broken (F1) |
| D2: the piecer is bound by the reach `lym tender` gives | broken in part (F14) |
| D2/Constraints: `stopclass.Settle` answers `halts` and `full` alike | held |
| D2/D10: only `off` read `drift.judge_ask_parent` | held, but the row also holds two unnamed behaviours (F5) |
| D3: a held round at the hard cap goes to the parent | held |
| D4: overrides never give the module a step | held |
| D4: rows keep today's enforcement column | broken (F15) |
| D5: the mailbox is drained once | broken (F4) |
| D5: today's hold carries an `[operator] held` line | broken (F8) |
| D5: a stale run relay sends items to the orch | held |
| D6/D7: release offers "as today's module does", read through `lym board list` | broken (F9) |
| D6: a verb's refusals bind the module as they bind an agent | broken for an unnamed child (F13) |
| D6: a dropped triage line is listed again when due | broken (F7) |
| D7: the module's timer replaces the dobby's intake step | broken (F10) |
| D8: bounds of `lym board triage start` | broken (F2) |
| D8: the dobby concludes from the record with no entry of its own | broken on upgrade and on an owed hand-on (F11) |
| D8: the tidy re-check guards a removal | broken for an amended note (F12) |
| D10: one reinterpretation on beam and profiles covers the drift key and the cells | broken (F16) |
| D10: local layers are carried on every walk, as earlier renames are | broken (F17) |
| Constraints: `lym board intake start` has no payload and refuses off the prime's owner | held |

**Findings**

**F1. BLOCKING, design, decision-record.md D2 `knock-off`.**
- Today's post is not gated by `SlackReach`.
- `chaseStall` posts on the row's verdict, the stall kind and the time stood. It calls `Reach()` only after the post, to decide whether the orch still needs the line.
- Counterexample: the Slack button is off and a gate stall outlives its chase. Today the relay drops the post and `sendOrch` then tells the orch. With the gate as written, no post goes and nothing states that the orch gets the line, so the stall stands silently.
- Fix: state that the post's line goes to the orch where the check fails, and correct the claim.
- Evidence: internal/dobbyengine/knockoff.go:659-683; internal/beamcli/dobbycreel.go:24.

**F2. BLOCKING, design, D8 `lym board triage start`.**
- The stated bounds are only a live strand and the owner machine. Nothing bounds who calls it, at which cell, or over which notes.
- Counterexample: a run agent files a note, then runs the verb on it. The board refuses that agent a task (`checkTaskCreation`), but exempts the triage strand the record names, which creates the task and may release it.
- At `halts`, the orch or any session can run it although `note-to-task` reads `operator`.
- The verb also skips the dobby's own filters for beam, `triage_skip`, held notes and `Decision for` notes. The board guard rechecks only outsider text, parks, waits on notes and the feature release.
- Fix: refuse unless the row's verdict at the notes' level gives the module the step, refuse run agent sessions, and name the note checks the verb repeats.
- Evidence: internal/boardengine/taskguard.go:57-75; internal/boardengine/triageguard.go:190-240; internal/dobbyengine/triage.go:388-404.

**F3. BLOCKING, design, D2 arbiter bullet and rationale.**
- The two rules do overlap. `RuleBudget` opens the accept over open BLOCKING findings when the fixer report defers at least as many.
- The Bouncer escalates just such a round. At `halts` the arbiter accepts it today; at `full` the `none` cell closes the accept.
- A clean round does not reach the arbiter at all for an open finding, since the Bouncer escalates only while a BLOCKING key is open.
- The bullet also drops the segment's one continue, which the arbiter may take over a held round today, although it says "all as at `full` today".
- Fix: say whether the deferred-findings accept stays or goes at each level, and that the one continue stays.
- Evidence: internal/arbiterstop/budget.go:36-63; internal/shedadapters/bouncer.go:1572-1599.

**F4. BLOCKING, design, D5 takeover.**
- The mailbox is drained "once", at the first tick, but replies to `AUTONOMY` arrive later.
- Counterexample: the old module forwarded a question, and the orch answers it an hour after the upgrade with `lym creel post --reply <id>`. The reply goes to `AUTONOMY`, which nothing now reads for replies, and no module runs at `halts`.
- The run relay holds the entry and keeps the original tended, so creel never falls back. `settleForward` settles only on an unanswered or moved original, so the asker keeps waiting.
- A process on an older build has the same effect: it reads the old tick file as fresh for five minutes and posts to `AUTONOMY` after the drain.
- Fix: the run relay keeps reading `AUTONOMY` mail that answers a taken-over forward, or is a run's post, until no such forward is left.
- Evidence: internal/autonomyengine/mailbox.go:213-228, 290-312; internal/autonomyengine/relay.go:257-291; internal/orchroute/runpost.go:129; internal/autonomyengine/paths.go:27.

**F5. MEDIUM, design, D2 rationale and `drift-judge`.** The "sees no change" claim fails three ways:
- `beam.orch_wake_batched` ships as `landing,lym-settle`. At `halts` the row reads `orch` today, so landing lines wake the orch; now they wait for the report.
- A hub on the shipped default is at `off`. Its `judge_ask_parent` goes from false to true, and its raddle approval goes from the operator's pane to the parent.
- `drift-judge` also forces `judge_interactive` off, and sets `Autonomous`, which halts the run when the parent's ask ends unanswered. The record names neither. A hub with `judge_interactive: true` now waits on the operator at `full`, unflagged by D10, and an unanswered ask may store the rulings without agreement.
- Evidence: internal/dobbyengine/template.yaml:8, 21; internal/dobbyengine/reportflush.go:91; internal/driftengine/config.go:120-126; internal/driftengine/verify.go:871-880; internal/loomengine/raddletable.go:49-63.

**F6. MEDIUM, design, D1 rationale, D10.**
- `off` and `halts` also differ in `queue-move`, `set-other-key` and `set-capacity`: `operator` at `off`, `orch` at `halts`.
- A hub carried from `off` therefore gives its orch queue, config and capacity writes.
- A dormant `<row>@halts: orch` cell, such as `release-draft@halts: orch`, becomes live on that hub.
- Fix: state the widening in D10 and name it in the notice.
- Evidence: internal/stopclass/actions.go:335-340, 423-434.

**F7. MEDIUM, design, D6 "drops the item".**
- `postTriage` marks a line's notes as seen, and as due-listed, once the post returns without error.
- Counterexample: the module takes a line while an agent lives and drops it. The notes are then not fresh, and come back only after `beam.triage_wait_h`, 24 hours by default. A line for a second level on the same tick meets the same refusal.
- Fix: hand the refusal back to the dobby so the notes stay fresh, as today's in-flight check does.
- Evidence: internal/dobbyengine/triage.go:519-554; internal/dobbyengine/template.yaml:29.

**F8. MEDIUM, design, D5 and its criterion.**
- Today a `settle: operator` halt is held with no held line, because its knock-off is already posted. The `[operator] held` line belongs to the `RoundHeld` case, which D3 removes.
- As written, Slack gets two operator asks for one halt.
- Fix: drop the line, or state that it is new.
- Evidence: internal/autonomyengine/held.go:72-78, 102-123.

**F9. MEDIUM, design, D6/D7/D8 release offers.**
- Today's plan leaves out drafts the raddle store lists as filed, and fingerprints the whole entry. `lym board list` prints neither the filed mark nor the body, and D6 bars the board package.
- Counterexample: a part a raddle run filed and left in draft is offered, and the orch releases it.
- Fix: name the source of the filed set and of the change check, such as `revised`, or add the field to the verb.
- Evidence: internal/autonomyengine/release.go:157-160, 190-198, 355; internal/boardengine/brieftask.go:24-30.

**F10. MEDIUM, design, D7 intake timer.**
- The dobby's step leaves out issues an earlier agent reported failed, and posts the waiting line when no trusted issue is open. `lym board intake start` does neither.
- Counterexamples: one failed issue starts an agent every interval. One untrusted issue alone returns `waiting` with no agent, so no conclusion line ever tells the orch.
- Fix: say where the failed and waiting memory goes, and that the module mails the verb's `waiting` list.
- Evidence: internal/dobbyengine/intake.go:206-266; internal/boardcli/intakestart.go:119-146.

**F11. MEDIUM, design, D8 triage record.**
- An older dobby's agent in flight lives in the state record's `TriageAgent`: directory, deadline, marks, waits and owed hand-on. The old triage record holds only strand, listing and releases, so the new dobby cannot conclude it. D5 takes over the relay's state, and nothing covers this.
- An owed hand-on whose orch is down also has a dead strand. "Refuses while the record names a live strand" then lets the next start overwrite the record and lose the hand-on.
- Fix: carry `TriageAgent` over, and refuse while a record is unconcluded.
- Evidence: internal/dobbyengine/triageagent.go:96-127, 303-326; internal/boardengine/triageguard.go:21-29.

**F12. MEDIUM, design, D8 Tidy.**
- The re-check covers kind and flags, not content.
- Counterexample: the agent lists a note; before the module acts, the orch adds a new finding to it, as board policy asks. The module removes both. Today the agent removes the note in its own pass.
- D8 also does not say what happens to a removal list that does not parse.
- Fix: the list carries the note's `revised` as the agent read it, the module skips a changed note, and an unreadable list goes to the orch.
- Evidence: internal/heddleengine/board-policy.md, Notes; contracts/stencils/beam/beam-template-board-tidy.md step 2; internal/boardengine/brieftask.go:26.

**F13. LOW, design, D6 bound.**
- The board reads a caller with no strand name as the operator, so a module child without `LYM_STRAND_NAME` passes guards an agent meets. The child's identity is never stated. I did not find what the dobby's environment carries.
- Fix: state the name the children write under.
- Evidence: internal/boardengine/taskguard.go:42-48; internal/boardcli/runsettings.go:264.

**F14. LOW, design, D2 piecer.**
- `lym tender`'s reach covers the `hold` and `respawn` verbs only. `resume` and `goto` run `env -C <worktree> lym loom …`, which that check does not see, and they now open at `halts` too.
- Fix: name what bounds those two.
- Evidence: internal/dobbyengine/piecer.go:83-87.

**F15. LOW, consistency, D4.**
- `tidy-remove-note` would keep its board-policy enforcement although Go now acts on it, and `code` is defined as a row production Go asks `Decide` for.
- Evidence: internal/stopclass/actions.go:196-197, 552-557.

**F16. MEDIUM, design, D10.**
- A reinterpretation's `Rewrite` gets and returns only its own module's hub base file. One registered for beam and profiles cannot drop `drift.judge_ask_parent` from `drift.yaml`.
- It only flags worktree files, and the every-walk rename handles scalar values, not entries of `beam.autonomy_cells` in a beam's tracked file.
- A leftover cell there names no cell, so `CheckAutonomyCells` refuses every later beam config write in that stack.
- Fix: register one for drift, name the worktree-file carry for both, and add the removed rows to `removedAutonomyRows`.
- Evidence: internal/configreg/configreg.go:114-128; internal/hubreconcile/reinterpret.go:56-90; internal/dobbyengine/reinterpret.go:608-645; internal/dobbyengine/autonomycells.go:152-176.

**F17. MEDIUM, design, D10 local layers.**
- Earlier level renames ran once per machine in local layers, behind a marker. Only tracked worktree files and `run_settings` are renamed on every walk.
- The prime's own local file is never rewritten, only flagged, so `autonomy: off` there stays refused until a hand edit.
- Fix: correct the claim, and state the new carry and the prime's case.
- Evidence: internal/hubreconcile/reinterpret.go:201-207; internal/dobbyengine/reinterpret.go:420-426.

**Tool calls** (no throwaway repository created)
1. internal/boardengine/triageguard.go from line 280 and the listed-task fields: context stopped at line 245, and the `lym board list` schema was missing.
2. The dobby's spawn environment and `intakeagent.Start`: neither was in context; the environment search found nothing decisive.
3. `slackProgramPost`, `driftengine/verify.go`, and the rest of `autonomyengine/relay.go`: needed to check whether the post is gated, what `Autonomous` controls, and how a forward settles.
