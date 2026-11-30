```yaml
lens: interactions
outcome: reported
```

Task: interactions lens, round 2. I checked pairs of decisions in the decision record that act on the same state or ordering.

**Pairs checked**
- D2 × D4: a render failure leaves no attempt, so D4 sees only a failed spawn or a driver that died mid-spawn. Held.
- D2 × D3: D2 writes no attempt, and D3 hands over on the newer-copy refusal with nothing left to attach to. Held.
- D3 × D5: the hand-over retracks the stop as stale-build, `recordHalt` stamps any non-empty class, so a failed successor spawn stays with the existing chase. Held.
- D3 × D9: a stale-build halt is stamped and stays with the existing kinds' precedence. Held.
- D4 × D5: both are keyed on the stop key, D5 excludes a live arbiter, and D9's precedence settles the overlap. Held.
- D4 × D9 with the existing `settle: orch` chase: the D4 chase covers the later halt chase while the D4 stall stands. Held.
- D5 (wait by design) × D1/Goal ("no run stalls silently") and × D9's action for D5: broken (I1).
- D5 declared waits × D6 and D8: they share one definition and are applied alike. Held.
- D6 × D7: while a gate is held, the `waitLive` reading keeps the idle condition off. Held.
- D6 × the existing question kind under D9: a slow chase does not cover a severe stall. Held.
- D7 × D9 chase timing × the notice replacement in D7: broken (I2).
- D7 or D4 × the existing driver and question kinds under D9's "covered … never chased": broken (I3).
- D8 × D9: slow kind, never severe. Held.
- D10 × D11: one record, one lock, and the dobby's start records the prime's orch. Held.
- D10 × D12: the record carries the starter's orch, and the dobby concludes at every level. Held.
- D10 (split notes record their issue) × D15 (a new note must record a listed issue): consistent. Held.
- D10/D15 (`lym board intake` left unbounded) × D13 (author check on bug notes only) × D14: broken (I4).
- D13 (mail once, author check at mail time) × D10 fold × D14 promote later: broken (I4, second path).
- D13 watermark × D13 "first sees it after the watermark" × the state D13 keeps: broken (I5).
- D13 × D14: bundling merges only listed notes, each already checked. Held.
- D14 × D15: the release refusal is keyed on the intake role, and the orch is still admitted. Held.
- D14 × D16: the glossary's task line matches D14. Held.
- D1 (gate on the prime's level) × D13 (each note's own level): both are required, so a note under a `full` sub-beam with the prime at `true` is not triaged. Consistent with Scope. Held.
- Constraint "changes nothing else in those three" × D9: precedence is the only change. Held as worded, but I3 shows its effect.

**Findings**

I1 — BLOCKING, design, `_lym/discussion/decision-record.md:80`
- D5 treats every awaiting stop with an empty class as a wait by design. But the only producer that returns Awaiting is the Bouncer escalation (`internal/shedadapters/bouncer.go:1721`).
- An empty-class awaiting stop is therefore a review escalation the arbiter does not admit:
  - a cause outside the arbiter's list, `internal/arbiterstop/arbiterstop.go:116-122` ("goes to the run's parent");
  - an unreadable escalation;
  - a batten-driven run, whose `EscalationPending` is always false (`internal/battencli/drive.go:400-403`).
- The driver relays its parent notice and hands back (`internal/sheddriver/driverules.go:299-302`), with class "" (`internal/sheddriver/stopidentity.go:58-59`) and no stamp.
- The orch must settle that stop with circling verbs, yet D5 never chases it. That contradicts the Goal and D5's own rationale ("none is a halt the orch settles").
- AC D5's row "a planned awaiting relay stop … is not chased" pins the gap.

I2 — MEDIUM, consistency, `_lym/discussion/decision-record.md:116`
- D7 says the chase replaces the gate-hold notice, so "one hold sends one line", and the notice goes only while the chase is held or its send fails.
- Neither D7 nor D9 says when a D7 stall is chased. The support log's Turn 4 and the existing `chaseStall` (`internal/dobbyengine/severe.go:421`) put it `beam.halt_chase_min` after the stall opens.
- The notice fires at the bound itself (`internal/dobbyengine/gatehold.go:114-118`), before any chase is due. So either the hold gets both lines, or nothing goes until the chase.
- AC D7 ("autonomy true gets the chase and no gate-hold notice") cannot be met as written.

I3 — BLOCKING, design, `_lym/discussion/decision-record.md:148`
- Under D9, a later stall at a key covered by a severe chase is "recorded as covered and never chased", and the key stays in memory until the stop key or row moves on (`:153`).
- Counterexample: a D7 gate stall is chased at row R. While it stands, R's driver dies past its respawn cap, or an agent asks a question. That stall is covered. The gate hold then ends because the holder died, so the D7 stall is never posted as severe.
- A capped driver makes no progress, so the row never moves, and the driver stall is never chased or posted. The same happens to a question stall opened under a standing D4 chase at a halted stop key.
- This contradicts D9's rationale that each stall that can go severe gets one severe post. The rule that "once the chased stall has ended" only slow kinds are covered (`:149`) applies only to stalls that open after the end.

I4 — BLOCKING, design, `_lym/discussion/decision-record.md:254`
- D15 bounds only writes "beyond `lym board intake`", and D13's author check covers only bug notes, at mail time.
- Path 1: the intake agent folds an outsider's issue into an existing released task with `lym board intake import {"into":&lt;task&gt;}`. `foldIssue` appends the issue body and comments to any entry (`internal/boardengine/intake.go:278-305`); only a run-held entry is refused. The dobby then starts that task, with outsider text and no operator step.
- Path 2: the agent folds an outsider's issue into a bug note D13 already mailed. Mail-once (`:221`) never re-checks the note, and D14 promotes it.
- Both break D13's rationale (`:229`) and D15's (`:262`) that outsider text never starts work.

I5 — MEDIUM, design, `_lym/discussion/decision-record.md:216`
- D13 keeps only the watermark and the set of notes mailed (`:221`). Yet "new" means "first seen as a bug note after the watermark", and a note created earlier but labelled `bug` later must count as new.
- With no record of which bug notes existed at the watermark, the first tick after the watermark is set sees every older bug note for the first time and mails it. That contradicts `:222` ("notes from before then stay the operator's").
- Reading the creation or revised time instead misses or wrongly takes relabelled notes.
- AC D13 asks for both "a note seen before it is not mailed" and "created before, labelled after, is mailed", and the state D13 names cannot meet both.

No tool calls made.
