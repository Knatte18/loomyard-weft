```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I ran each function and branch the diff adds or changes with one concrete case.

**Per function or branch: the case I ran, and whether it is correct**

- `escalateRecording`, new record at the hard cap, full autonomy, open BLOCKING entry: the record is marked, the detail gets the operator text, and the Reason and notice are the operator's. Correct.
- `escalateRecording`, existing record (a re-call): the header is read again and the mark is read back. Correct. A record from an older binary has no key, reads false, and keeps the accept-only text, which is acceptable.
- `escalateRecording`, header read fails after `readEscalation` succeeded: returns `unreadableRecord`. Correct.
- `escalateRecording`, render fails while the round is marked: the record keeps the mark and the Reason names the operator. Correct.
- `awaitsOperator`, `FullAutonomy` nil, or below the hard cap: false. Correct.
- `awaitsOperator`, ledger unreadable: true. The accept verb sees the same ledger in `Unreadable` and refuses, so they agree. Correct.
- `awaitsOperator`, other unreadable inputs: the review file, an earlier decision file, or a record missing its marks. Wrong (finding 4).
- `awaitsOperator`, an amendment whose clamped cap is `AmendAllowance+1`, below `HardCap`: the round is marked. The way forward then fails (finding 1).
- `operatorSettles`, empty slug: renders the verbs with no suffix. Correct.
- `renderEscalation` with the mark set: the decide fragment is still the capped one, which offers accept. Wrong result (finding 2).
- `noticeWayForward` and `escalationReason` with the mark: operator text, for every cause. Correct, apart from finding 1's wrong way forward.
- `answerRoute`, closed scope, below the cap and at it: the bug-entry line is added and the in-scope line is dropped at the cap. Matches what `lym loom decision add` accepts for a bug-labelled entry. Correct.
- `writeEscalation` and `escalationHeader` with `omitempty`: absent key reads false. Correct.
- `ReadEscalationFacts`: copies `header.AwaitsOperator`. Correct.
- `loomArbiterSeam.AwaitsOperator`: nil `EscalationFacts` gives false; a recorded decision gives false; a read error goes to the driver, which logs it and reads false. Correct.
- `goDriver.facts`, level read fails: `hubgeom.Autonomy` returns Off, so the mark is never read. Inconsistent with the Bouncer (finding 3).
- `decideDrive` and `classOf` with `AwaitsOperator`: relay, hand back, `ClassOperatorStep`, and `Settle` at full returns operator. Correct.
- `ensureTracked`, recorded operator-step class: kept. Correct.
- `arbitrate`, `Judge` error: question plus relay, two notices. Correct for a spawn failure. Partial-start case in finding 5.

**Findings**

1. **MEDIUM**, design, `internal/shedadapters/bouncer.go` `operatorSettles` / `awaitsOperator`
   In an amendment, the operator's way forward "raise the perch's hard cap and run continue" does not settle the round.
   - `atHardCap` clamps the cap to `min(AmendAllowance+1, HardCap)` (bouncer.go:1398–1407), so raising `HardCap` leaves the clamped cap unchanged whenever `AmendAllowance+1 <= HardCap`.
   - The continue verb checks only the perch cap (`perchHardCap`, circling.go:153–157), so it passes.
   - `settleUnconverged` then retires the continue and re-escalates with cause hard-cap (bouncer.go:1361–1367).
   - The operator ends up in a loop. The key that has to rise is `loom.review.amend_max_bounces`.

2. **MEDIUM**, design, `internal/shedadapters/bouncer.go` `renderEscalation` (fragment choice)
   A round marked as the operator's still gets a brief that says it "can only be accepted" with `lym loom circling accept`.
   - `renderEscalation` picks `bouncer-fragment-decide-capped` on `atHardCap` alone, ignoring the mark (bouncer.go, the line after the fragmentName assignment).
   - For cause decision, the decision fragment's `decide_verbs` also offer accept at the cap.
   - The brief therefore offers a verb that is refused under full autonomy, and contradicts the operator text appended to its own cause detail and the doc comment's claim "the brief … name the operator's ways forward, not an accept".

3. **LOW**, design, `internal/loomcli/drivewiring.go` driver `Autonomy` vs `internal/loomcli/wiring.go` `FullAutonomy`
   With an autonomy level that does not read, the Bouncer marks the round as the operator's, but the driver never reads the mark.
   - `FullAutonomy` counts a failed read as full (wiring.go:949–953).
   - The driver's `hubgeom.Autonomy` returns `AutonomyOff` on failure (hubgeom/autonomy.go:30, `autonomyReadFailed`), so `facts` skips the mark (drive.go:1052).
   - The round goes to the arbiter and then the orch, and the notice says "while beam.autonomy is full", which hides that the real cause is an unreadable level.

4. **LOW**, design, `internal/shedadapters/bouncer.go` `awaitsOperator`
   The mark covers fewer unreadable inputs than the accept verb refuses on.
   - The accept refusal uses `ReadEscalationFacts.Unreadable`, which also counts an unreadable review or fixer report, an unreadable earlier decision file, and a record missing its marks (escalationfacts.go:83–103).
   - `awaitsOperator` checks only the recorded unreadable and live-red marks and the ledger.
   - A hard-cap round under full autonomy that fails only on those other inputs is left unmarked while accept is refused: the original dead end.

5. **LOW**, design, `internal/sheddriver/drive.go` `arbitrate` (the error hand-back)
   The new question tells the parent to "decide it yourself" even when the arbiter may still be running.
   - This happens when `recordStartedArbiter` fails and stopping the strand also fails (shedarbiter/call.go:327–333).
   - The parent and a live arbiter that nothing tracks can then both settle the stop, which is the double-decision race this entry describes.

6. **NIT**, consistency, `internal/sheddriver/drive.go` `arbitrate` question text
   The question embeds `err`, whose text ends with `arbiterstop.HandBackWayForward` ("way forward: report the stop to the run's parent in the stop report…", arbiterstop.go:26). The parent therefore receives an instruction to report to itself.

I created no throwaway repositories and made no tool calls.
