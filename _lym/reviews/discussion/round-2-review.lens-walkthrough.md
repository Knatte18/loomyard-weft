```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision's mechanism end to end on one concrete case and checked the end state against the decision's stated purpose.

**Decisions walked**
- D1: a run at `true` with a new stall kind. Held: the chase runs on the probe tick inside `severeHalts`.
- D2: a render failure in `settleFresh`. Held. The attempt dir and verdict path can be computed from `number` before `WriteArbiterAttempt` (call.go:223-243). Render then fails, nothing is written, and the next `Settle` finds no attempt at the key and spawns fresh.
- D3: `Prompt` returns `NewerBoardCopyError` at an awaiting escalation. Held. `Settle` returns the render error unwrapped (call.go:262-263) and `Seam.Judge` passes it through raw, so `errors.As` reaches it. The successor driver finds no attempt (D2) and spawns afresh.
- D4: `Shuttle.Start` fails, which leaves an empty-guid attempt, then a hand-back and the lock released. Held. The stall opens after the grace and the orch is told. A later `lym loom resume` attaches to the empty attempt and hands on with `CauseMissing` (call.go:170-176). This matches "settle as a hand-back of the arbiter".
- D5: a review escalation whose cause the arbiter does not admit. **Broken.** See W1.
- D6: an idle run at Raddle-Write in interactive mode after a passing proposal. Held, because it is a declared wait.
- D7: a gate hold reaching its bound under `true`. **Broken.** See W4.
- D8: a run resumed after a long halt at the same row. **Broken.** See W5.
- D9: a D7 chase at row R followed by a dead driver past the respawn cap at R. **Broken.** See W2.
- D10: the orch runs `lym board intake start`. Held, with a LOW gap: the verb's own listing step is unstated (W7).
- D11: an issue whose import keeps failing. Held. Imported issues already drop out of `intakeList`, so the failed set guards import failures only.
- D12: the agent writes its report and then `done`. Held.
- D13 watermark: a first run with existing bug notes. **Broken.** See W6.
- D13/D15 outsider text: an outsider issue folded into a released task. **Broken.** See W3.
- D14: two notes on one package are bundled, merged and promoted as darn light. Held.
- D15: the intake strand name carries no slug. Held: the role-keyed guard covers what `IsRunAgentSession` misses.
- D16: text only. Held.

**Findings**

- **W1 — BLOCKING, design, `_lym/discussion/decision-record.md:80`.** D5's "wait by design" exempts the halts the orch must settle.
  - Bouncer escalations are the only producer that returns `Awaiting` (`internal/shedadapters/bouncer.go:1721`).
  - `EscalationPending` is the arbiter's eligibility, not whether an escalation is pending (`internal/sheddriver/driverules.go:183-185`, `internal/shedarbiter/seam.go:18-19`).
  - `arbiterstop.Check` refuses an escalation whose cause "goes to the run's parent", one that is unreadable, and one with no pending escalation (`internal/arbiterstop/arbiterstop.go:112-124`). Each of these falls through to `driveActionRelayHandBack` (`driverules.go:299-300`).
  - `classOf` gives that stop the empty class (`internal/sheddriver/stopidentity.go:58-59`), so `recordHalt` stamps nothing (`stopidentity.go:255-256`).
  - D5 calls that awaiting reason a wait by design and never chases it. Yet the stop is a review round handed to the orch to rule on with circling verbs. It is the silent halt the Goal forbids, and the rationale's "none is a halt the orch settles" (record line 99) is false.
  - Fix: only a stop that waits on something other than the orch is a wait by design, and D5 names it. Every other empty-class awaiting relay is D5's. Add an AC D5 row for an awaiting escalation the arbiter refuses.
- **W2 — BLOCKING, design, `_lym/discussion/decision-record.md:148`.** D9's cover can silence a severe-kind stall for good.
  - Case: a D7 chase at row R of a running run. While it stands, the driver dies past its respawn cap. That driver stall (`internal/dobbyengine/severe.go:341-357`) is a severe kind at R, so it is "recorded as covered and never chased".
  - The gate hold then ends with the dead driver, before D7's severe interval. The key stays until the row moves on (line 153), and a dead driver never moves the row.
  - Result: no chase and no severe post, under `full` too. The same holds for a question asked while a D4 or D7 chase stands.
  - This breaks the Goal and the rationale's "one severe post per stall".
  - Fix: a covered stall that outlives the stall covering it is chased then, from that end. Add an AC row for it.
- **W3 — BLOCKING, design, `_lym/discussion/decision-record.md:254`.** Outsider text reaches a started task through a fold.
  - `lym board intake import` with `into` appends the issue body and every comment to any existing entry. `foldIssue` has no kind check (`internal/boardengine/intake.go:278-310`), and only a run-held entry refuses it (`contracts/orchrole/role-intake.md:40`).
  - Under `full`, an outsider's issue spawns the agent with no operator step. The agent can fold it into a released, not yet started task, which its parent's dobby then starts.
  - D13's author check reads bug notes only. D15 bounds upserts and `close` but leaves the import fold unbounded.
  - The same path reaches a bug note already mailed, since D13 checks authors only when it mails the note.
  - This contradicts D15's rationale (record line 262) and D13's (line 229).
  - Fix: the board guard refuses, from the intake role's strand, a fold into an entry of kind task. D14's orch re-reads the authors before it promotes. Add AC rows for both.
- **W4 — MEDIUM, consistency, `_lym/discussion/decision-record.md:116`.** D7's "one hold sends one line" has no chase time to rest on.
  - D7 never says when its chase goes, and the default chase waits `beam.halt_chase_min` after the stall opens (`severe.go:416-423`).
  - The notice goes at the bound (`internal/dobbyengine/gatehold.go:113-118`), when no chase line has been sent yet. So the notice goes and the chase follows: two lines for one hold.
  - Fix: state that the D7 chase goes when the stall opens, or that the notice waits for the chase interval.
- **W5 — MEDIUM, design, `_lym/discussion/decision-record.md:125`.** D8 never says what the row's time counts from.
  - Case: a run halts at row R for hours, and the orch resumes it. Row and history length are unchanged, so a clock counted from the newest history entry, or from the last change, reads the whole halt as overrun and chases at once.
  - The quiet notice avoids this by counting from the state episode's since (`internal/dobbyengine/runnotice.go:223-228`, `:321-327`).
  - Fix: state that D8's clock starts at the later of the last row or history change and the start of the current running episode.
- **W6 — MEDIUM, design, `_lym/discussion/decision-record.md:216`.** D13 keeps no record that tells a note present at the watermark from one labelled `bug` later.
  - The state record keeps only the watermark and the mailed set (line 221).
  - Case: on a first run, the watermark is set at the start, and the first triage tick sees every existing bug note for the first time, after the watermark. It mails them all, against line 222.
  - Using the created time instead drops the case on line 216: a note created earlier and labelled `bug` later.
  - Fix: the state record keeps the set of bug notes seen when the watermark was set, or of notes seen at all. Only a note outside it is new.
- **W7 — LOW, consistency, `_lym/discussion/decision-record.md:168`.** D10 never says that `lym board intake start` lists the issues itself, or what it does on an empty listing.
  - The record keeps "the issue numbers of the listing the agent was started on", but the verb has no stated listing step.
  - The agent's own `list --full` may also show issues opened after that listing. It can import them, since import has no listing check, but D15 refuses a split note recording such an issue (line 254).
  - Fix: state that the verb lists, refuses or starts nothing on an empty listing, and bounds import to the recorded listing as `close` is.

**Tool calls**
1. `internal/shedarbiter/call.go` grep and `internal/loomcli/raddleverbs.go` grep: the attempt write order (D2) and whether the raddle wait is a running row (D6). The manifest did not cover call.go's spawn path.
2. `internal/shedarbiter/call.go:210-262` and `internal/loomcli/raddleverbs.go:100-150`: the attempt record fields before the render, and the propose and notice flow, to walk D2 and D6.
3. `internal/shedarbiter/call.go:128-200` and `:262-300`: how `Settle` attaches to an existing attempt and handles a spawn error, to walk D3 and D4 after a resume.
