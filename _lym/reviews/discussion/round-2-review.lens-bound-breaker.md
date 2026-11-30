```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: I attacked every bound, guard and claim about existing code in `decision-record.md`.

Claims attacked:
- D2, render before the attempt record, so a render failure spends no spawn: held.
- D3, only `NewerBoardCopyError` takes the hand-over, and `handedOver` is read directly: held.
- D4, "a driver that dies … is respawned by batten, takes the lock inside the grace": broken (F-a).
- D4, the live-strand check stops a double settle: held.
- D5, "relay stops … none is a halt the orch settles", and the empty awaiting class as wait by design: broken (F-b).
- D5, declared waits keyed by row: broken at the edges (F-b, second half).
- D7, "one hold sends one line": broken (F-c).
- D9, "a slow kind's chase never silences a stall that can go severe", and one severe post per stall: broken for a severe stall that opens under a standing severe chase (F-d).
- D11, an imported issue whose close failed is not listed again: held (`intakeList` filters recorded issues).
- D11, the failed set and the interval bound: held.
- D13, outsider text never starts work: broken by fold-into-entry and by a fold after mailing (F-e).
- D13, the watermark keeps notes from before it with the operator: broken, the state cannot tell them apart (F-f).
- D15, "beyond `lym board intake`, the agent writes the board only with…": broken, because the intake verbs themselves are not bounded (part of F-e).
- D15, release refusal: held. A release is a board write under the same guard.

Findings:

F-a — MEDIUM, design, `_lym/discussion/decision-record.md:66-67` (D4)
Summary: the grace rests on a false claim. An arbiter runs only at a halted stop (awaiting escalation, or blocked when the arbiter judges first), and batten never respawns a halted child. So no respawned driver takes the lock inside `driverStartGrace`. A driver that dies mid-spawn leaves a halted run that nothing restarts. The live-strand check alone holds the chase off, and once the arbiter's envelope lands, D4's "no envelope" condition fails. The stop is then left to D5 with no hand-back notice for the orch's action to follow.
Evidence: `internal/battenshed/innerrun.go:356` ("A halted or done child is never re-spawned"); `internal/sheddriver/driverules.go:297` (arbiter only at an awaiting escalation); `internal/dobbyengine/runnotice.go:50` (`driverStartGrace` = 1 minute).
Fix: drop the batten-respawn rationale. State what the grace guards against, which is the gap between the spawn and the strand's record against the live-strand lookup. State what the orch does at a halted run whose arbiter finished with no driver alive to act on its envelope.

F-b — BLOCKING, design, `_lym/discussion/decision-record.md:80-82, 99` (D5)
Summary: the only producer that returns Awaiting is the bouncer's escalation. An "awaiting stop that is no review escalation" is therefore a review escalation the arbiter does not admit. That covers a cause that "goes to the run's parent", an unreadable escalation, and every batten-driven run, whose seam answers false. `decideDrive` relays it to the parent orch, which must settle it with a circling verb. `classOf` gives it the empty class, so D5 exempts it as a wait by design and no kind ever chases it. That is exactly the silent stall the Goal forbids.
Secondary: declared waits are keyed by row, not by a waiting state, so an unstamped halt (a restep or a network failure) at PR-Review, Sampler-Session or Beam-Await is exempted too.
Evidence:
- `internal/shedadapters/bouncer.go:1721` (sole `return shedengine.Awaiting`)
- `internal/arbiterstop/arbiterstop.go:116-122` (non-admitted causes go to the parent)
- `internal/battencli/drive.go:400-403` (batten answers false)
- `internal/sheddriver/driverules.go:299-300` (relay hand-back)
- `internal/sheddriver/stopidentity.go:58-59` (empty class)
Fix: an awaiting relay hand-back is an unsettled halt for D5, so drop the wait-by-design exemption or limit it to a named planned wait. Apply declared waits only while the run is running at that row, not halted there. Change AC D5's "planned awaiting relay stop … is not chased" row to match.

F-c — MEDIUM, consistency, `_lym/discussion/decision-record.md:116-117` (D7)
Summary: D7 states no chase delay. If it takes the default chase delay of D5 and D6 (support log Turn 4: "the halt, idle and gate kinds after `beam.halt_chase_min`"), the gate-hold notice is due at the bound while the chase is not yet sent. Under the rule "a hold whose chase line is sent gets no notice", the notice goes first and the chase follows, so one hold sends two lines.
Evidence: `internal/dobbyengine/gatehold.go:113-118` (notice at the bound); `_lym/discussion/support-log.md:37`.
Fix: state D7's chase delay: either at once, or the notice is held off while the chase is pending. Add an AC D7 row with a hold past its bound under `true` that sends exactly one line.

F-d — BLOCKING, design, `_lym/discussion/decision-record.md:148-153` (D9)
Summary: a stall that opens while a severe chase stands is "recorded as covered and never chased", and the key stays until the stop key or row moves on. That outlives the covering stall.
Counterexample: a D7 gate stall is chased at row R. While it stands, a creel question is asked, or the driver dies past its respawn cap at R. The gate hold then ends because the driver died, before D7's severe interval. The question or driver stall stays covered for good: the row never moves, since a dead capped driver makes no progress, and it is never chased or posted. This breaks the role's promise that lym posts an unanswered question as severe, and the Goal.
Evidence: `_lym/discussion/decision-record.md:148, 153`; `internal/dobbyengine/severe.go:239-259` (stalls rebuilt from readings each tick, so "covered" must be a separate memory); `contracts/orchrole/role-autonomy.md:104`.
Fix: a covered stall is covered only while its covering stall stands. Once that ends, a still-standing covered stall of a severe kind is chased from that moment. Add an AC row: a D7 chase, a question under it, D7 ends, and the question is chased and, under `full`, posted.

F-e — BLOCKING, design, `_lym/discussion/decision-record.md:213-219, 254-262` (D13, D15)
Summary: outsider text reaches a started task by two paths D13 never checks.
- `lym board intake import {"into":…}` folds an issue's body and every comment into any existing entry, a released task included, since only a run-held entry is refused. D15 bounds upserts only "beyond `lym board intake`", and D13 checks authors only on bug notes. Under `full`, an outsider's issue can be folded by the automatically started agent into a released task's body, which its dobby then starts, with no operator step.
- A fold into a bug note after D13 has mailed it (mail-once) adds an outsider issue the orch never sees checked, and D14 then promotes the note.
Import and fold are also not bounded to the recorded listing; only close is.
Evidence: `internal/boardengine/intake.go:278-305` (`foldIssue`: any entry, body plus issues appended); `contracts/orchrole/role-intake.md:40` (only run-held folds refused); `_lym/discussion/decision-record.md:221, 254, 258`.
Fix: in D15, refuse from the intake strand a fold into any entry that is not a note, and an import of an issue outside the recorded listing. In D13/D14, re-read the authors when the orch promotes, or have the orch run the author check on the note's current issues before promoting. Add AC D15 and D13 rows.

F-f — MEDIUM, design, `_lym/discussion/decision-record.md:216, 221-222` (D13)
Summary: the dobby keeps only a watermark and the mailed set, so it cannot implement "new when first seen as a bug note after its watermark". On its first tick after setting the watermark, every existing bug note is seen for the first time after it, and all are mailed. That contradicts "notes from before then stay the operator's". Using the entry's `revised` time instead makes any old note that someone edits new.
Evidence: `_lym/discussion/decision-record.md:216, 221-222`; board entries carry `created` and `revised` only (`lym board get` output).
Fix: keep a set of bug notes already seen, seeded with every current bug note when the watermark is set. A note is new when it is absent from that set. Add an AC D13 row: an old bug note existing at watermark time is not mailed on the first tick.

Tool calls:
1. Searched for batten respawn timing and the board release functions. The manifest lacked batten's respawn rule, which the D4 claim cites.
2. Grep in `battenshed`. The first search missed the respawn condition's site.
3. Read `internal/battenshed/innerrun.go:345-500`, the respawn disposition, to confirm a halted child is never respawned.
