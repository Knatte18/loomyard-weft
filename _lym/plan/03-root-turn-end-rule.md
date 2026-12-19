# Card 3 — root-turn-end-rule

**Create:**
- `internal/shuttleengine/turnendrule.go`
- `internal/shuttleengine/turnendrule_test.go`
- `plan:internal/shuttleengine#turnEndChoice` -> `type turnEndChoice int`
- `plan:internal/shuttleengine#turnEndFacts` -> `type turnEndFacts struct`
- `plan:internal/shuttleengine#chooseTurnEnd` -> `func chooseTurnEnd(f turnEndFacts) turnEndChoice`
- `plan:internal/shuttleengine#TestChooseTurnEnd` -> `func TestChooseTurnEnd(t *testing.T)`

**Edit:**
- `internal/shuttleengine#Run.expiredTurnEnd`
- `cmd/lym#fileLengthRatchet`

**Uses:**
- `internal/shuttleengine/doc.go`
- `internal/shuttleengine#TestCompletionSignal_FileContractCallSites`

**After:**
- `2-root-gate-rules`

**Intent:**
Move the gated, ungated or held choice of `Run.expiredTurnEnd` (D2) into `chooseTurnEnd` in the new production file `internal/shuttleengine/turnendrule.go`.

- `turnEndFacts` holds whether the run is gated, whether every output file exists, whether a waiting turn end is recorded, and whether every outstanding task is a non-awaited shell past the bound.
  `expiredTurnEnd` fills them after its early return for an empty waiting list and after its once-per-shell log:
  the file check stays its own `allOutputFilesExist` call, and the shell fact is `unawaitedShellsPastBound(now)`, which only reads.
- `chooseTurnEnd` returns keep waiting, count as a Done, or hold:
  a gated run counts only with every file present and every shell past the bound;
  an ungated run counts whenever every file exists, holds a recorded turn end with a file missing and every shell past the bound, and otherwise keeps waiting.
- `expiredTurnEnd` keeps its task bookkeeping and its returns, choosing each from the value; the `allOutputFilesExist` call count of `expiredTurnEnd` does not change (D3).
- The extraction must not grow `wait.go`, a ratchet-listed file: the branches it replaces with a switch on the returned choice are no shorter than that switch, so the moved bookkeeping comments go with the rule.
  Lower its entry in `cmd/lym#fileLengthRatchet` to the length this card leaves; an unchanged length leaves the entry as card 2 set it.

`internal/shuttleengine/turnendrule_test.go` holds `TestChooseTurnEnd`, a `tier0` table test over `turnEndFacts` rows: each gated and ungated combination of files present, turn end recorded and shells past the bound, including the cases `TestPollEventsTick_OutstandingBackgroundWork`, `TestPollEventsTick_GatedWaitingWithOutputFilesIsNotAnArrival` and `TestRun_Wait_HeldTurnEnd` assert.
It runs in under 0.1 seconds of one `tier0` run.

**ImpactSummary:** One unexported `Run` method in `wait.go` delegates its choice to a new pure function; its signature and its four call sites in `pollEventsTick` are unchanged, one ratchet entry lowered.
