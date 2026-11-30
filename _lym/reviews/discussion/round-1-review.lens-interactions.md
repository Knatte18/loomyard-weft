```yaml
lens: interactions
outcome: reported
```

Interactions lens: check every pair of the record's decisions that act on the same state, and the acceptance criteria and constraints against the decisions they touch.

**Pairs checked**
- D2 × D3 (judge error path): held. A render error reaches the driver unwrapped. `shedarbiter.Seam`'s Judge returns `Call`'s error as is, and `Prompt` wraps the stencil read with `%w`.
- D2 × D4 (attempt with an empty `strand_guid`): held. After D2 such an attempt comes only from a failed `Shuttle.Start` or `recordStartedArbiter`, and D4 covers that.
- D2/D3 × D5 (a judge error other than the newer-copy refusal hands back, and "the chase covers the halt it leaves"): **broken**, F1.
- D3 × D5 (a hand-over whose successor spawn fails leaves the run parked): **broken**, part of F1.
- D3 × D9 (stale-build retrack, then the chase key): held.
- D4 × D5 (a live arbiter strand counts as a settling action; D4 covers an attempt with no strand): held.
- D4 × D9 (D4's stall key carries the attempt number; D9 allows one chase per stop key): **broken**, F4.
- D5 × the existing `settle: orch` and `settle: operator` kinds: held.
- D6 × D8 (both keyed per row on a running run, both never severe): held.
- D6/D7/D8 × the existing question and driver kinds under D9's precedence: **broken**, F2.
- D7 × the gate-hold notice: **broken**, F5.
- D10 × D12 (the report file's existence as the completion signal): **broken**, F6.
- D10 × D12 (who receives the `[dobby intake]` line): **broken**, F7.
- D10/D15 × D13 (notes the intake agent writes, and D13's author check): **broken**, F3.
- D11 × D12 (the intake record as the live-agent check; relisting after a no-report run): held.
- D13 × D14 (only listed notes; left-for-operator notes stay notes): held.
- D13 × D1/D14 (the prime's level decides triage, but a started task runs under its own beam's dobby): **broken**, F8.
- D14 × D15 (the guard refuses the intake role, not the orch): held.
- D14 × D16 (the glossary's `task` line): held.
- Constraint "changes nothing else in those three" × D9: **broken**, part of F2.
- AC D1/D9 × D9: no criterion covers a covered kind that is the more serious one; part of F2.
- AC D5 × D5's declared waits: the criterion asserts park-held halts go unchased, which pins the defect; part of F1.

**Findings**

**F1 — BLOCKING, design.** Location: `_lym/discussion/decision-record.md` D5, with D2 and D3.
- **Summary:** every driver hand-back parks the run, and D5 counts a park mark as a declared wait. So a halt the driver handed back is never D5-chased, and the "every other judge error … the chase covers" promise is false.
- **Evidence:**
  - `internal/sheddriver/drivehandback.go:150-153` says "Otherwise Park is called after the report is written", and line 199 is `return d.Park(d.ReportPath)`.
  - `internal/sheddriver/drive.go:522-561`: `handOver` leaves "the park", and a failed successor spawn "stays parked".
  - D5 names "a park mark" among the declared waits.
- **Consequence:** two cases go silent.
  - An unclassed hand-back (D5's own rationale case), and the #319 path for any render error other than the newer-copy refusal. After D2 that path leaves no attempt for D4 to see.
  - A D3 hand-over whose successor spawn fails.
- **Fix:** take the driver's hand-back park out of D5's declared waits. Count only a park the recipe makes as a planned wait, or `runfsm`'s Parked state. Correct AC D5 to match.

**F2 — BLOCKING, design.** Location: `_lym/discussion/decision-record.md` D9 "Precedence", against Constraints bullet 2.
- **Summary:** "one chase per stop key, or per row… a later kind at the same key is recorded as covered and never chased" also silences the existing question and driver kinds, and the D7 gate stall, whenever a D6 or D8 chase came first at that row. D6 and D8 never go severe, so the later stall loses both its chase and its severe post.
- **Counterexamples:**
  - An agent asks a creel question and goes idle. D6 fires first, and its action is "ask the idle agent for its state", not "answer the question". The question stall is covered and is never posted as severe under `full`.
  - A row overruns, D8 chases it, and then the driver dies past its respawn cap at the same row. The driver stall is covered and stays silent.
- **Evidence:**
  - `internal/dobbyengine/severe.go:249-258` keys question stalls per question, independent of the row.
  - The Constraint says the task "changes nothing else in those three".
  - Support log Turn 7: "D6 and the question stall both fire for one creel question — fixed by D9's precedence".
- **Fix:** let a covered kind that is the more serious one, meaning a severe-capable kind (question, driver, D4, D5, D7), still be chased after a D6 or D8 chase. Alternatively scope precedence to the severe-capable kinds only. Add an AC row for it.

**F3 — BLOCKING, design.** Location: `_lym/discussion/decision-record.md` D13, with D10 and D15.
- **Summary:** D13's author check reads only a note's issue. The intake rules D10 carries over split a comment into a note that may carry no `issues` field, and `hubissues` does not record comment authors. An outsider's comment on a token-author issue therefore becomes a bug note that D13 lists as trusted, and D14 can start it.
- **Evidence:**
  - `contracts/orchrole/role-intake.md`: a comment that is a separate finding "becomes a note of its own, written with `lym board upsert` and `\"kind\":\"note\"`, its body quoting the comment".
  - `internal/hubissues/hubissues.go:50-54`: "IssueComment is one comment on an issue, its author not recorded".
- **Fix:** have D13 treat any note the intake agent wrote, or any note split from a comment, as left for the operator unless the comment author is known to be the token's login. Alternatively record comment authors and carry the issue on split notes.

**F4 — LOW, consistency.** Location: `_lym/discussion/decision-record.md` D4 vs D9.
- **Summary:** D4 says its "stall key carries the attempt number, so a later attempt is a new stall". D9 says "a run gets one chase per stop key" and a later stall there is covered. A later attempt at the same stop key is therefore never chased, and D4's attempt-number key does nothing.
- **Evidence:** the D4 and D9 text. `internal/shedarbiter/call.go:140-145` (`Settle` reuses the attempt for the same key) shows the case is rare but reachable.
- **Fix:** state which rule wins.

**F5 — LOW, consistency.** Location: `_lym/discussion/decision-record.md` D7.
- **Summary:** the rationale says a second bound "would send two lines for one hold". But D7 keeps the notice ("The notice itself stays as it is") and adds a stall chase under the same condition and bound, so one hold still sends two lines: the `[dobby notice]` and the `[dobby chase]`.
- **Evidence:** `internal/dobbyengine/gatehold.go:113-118` posts at the same bound.
- **Fix:** say the chase replaces the notice for a driven run under autonomy, or drop the rationale claim.

**F6 — MEDIUM, design.** Location: `_lym/discussion/decision-record.md` D12, with D10.
- **Summary:** D12 concludes the agent "once its report exists". D10 has the agent write the report file with no completion marker, so a dobby tick between the file's creation and its last line stops the strand mid-write. The `[dobby intake]` line then misses issues the agent had not yet reported, though their imports or closes may already have happened.
- **Evidence:** D10 ("a report file the agent writes") and D12 ("once its report exists").
- **Fix:** conclude on the strand's end or on a complete-marker line, and give D12's AC a partly-written-report row.

**F7 — MEDIUM, design.** Location: `_lym/discussion/decision-record.md` D10, with D12.
- **Summary:** D10 leaves the orch's part as "handle the `failed` lines of the `[dobby intake]` line". D12 posts that line only "to the prime's orch". When the operator asks a non-prime orch to run intake through the verb, the asking orch never gets its report.
- **Evidence:** D10 and D12 text. `contracts/orchrole/role-intake.md` does not restrict intake to the prime's orch.
- **Fix:** record the starter's orch in the intake record and post there, or restrict the verb to the prime's orch.

**F8 — MEDIUM, design.** Location: `_lym/discussion/decision-record.md` D13 and D14, with D1.
- **Summary:** triage runs on the prime's `full` level, but it lists bug notes board-wide, including notes filed by runs under sub-beams whose `beam.autonomy` is `false` or `true`. D14's started task is then run by "its parent's dobby" under a beam whose own level forbids autonomous task starts.
- **Evidence:** D1 ("read with the prime's resolved `beam.autonomy`"); D14 ("so its parent's dobby starts it"); the Scope Out line ("Intake or triage under `beam.autonomy: true` or `false`").
- **Fix:** limit triage to notes whose beam resolves to `full`, or have D14 set the task's parent beam to one that does.

**Tool calls**
1. grep in `internal/sheddriver` for `handBack` and its park, and for the Judge wiring: to learn whether every hand-back parks and how Judge errors propagate, which my context lacked.
2. `drivehandback.go` `handBackRun` signature, `shedarbiter/seam.go` Judge body and dobby park reads: to confirm the park call and that the error is returned unwrapped.
3. `sed` of `internal/sheddriver/drivehandback.go:140-200`: to confirm that every hand-back calls Park.
