# Card 35 — shedadapters-entry-rules

**Create:**
- `internal/shedadapters/bouncerentryrules.go`
- `plan:internal/shedadapters#entryFacts` -> `type entryFacts struct`
- `plan:internal/shedadapters#entryStep` -> `type entryStep int`
- `plan:internal/shedadapters#decideEntry` -> `func decideEntry(facts entryFacts) entryStep`
- `plan:internal/shedadapters#judgeEndFacts` -> `type judgeEndFacts struct`
- `plan:internal/shedadapters#judgeEndStep` -> `type judgeEndStep int`
- `plan:internal/shedadapters#decideJudgeEnd` -> `func decideJudgeEnd(facts judgeEndFacts) judgeEndStep`
- `plan:internal/shedadapters#settleVerdictFacts` -> `type settleVerdictFacts struct`
- `plan:internal/shedadapters#settleVerdictStep` -> `type settleVerdictStep int`
- `plan:internal/shedadapters#decideSettleVerdict` -> `func decideSettleVerdict(facts settleVerdictFacts) settleVerdictStep`
- `plan:internal/shedadapters#TestDecideEntry` -> `func TestDecideEntry(t *testing.T)`
- `plan:internal/shedadapters#TestDecideJudgeEnd` -> `func TestDecideJudgeEnd(t *testing.T)`
- `plan:internal/shedadapters#TestDecideSettleVerdict` -> `func TestDecideSettleVerdict(t *testing.T)`

**Edit:**
- `internal/shedadapters#Bouncer.settledEntry`
- `internal/shedadapters#Bouncer.judgeCall`
- `internal/shedadapters#Bouncer.settle`
- `internal/shedadapters#Bouncer.unearnedCircling`
- `cmd/lym#fileLengthRatchet`

**Uses:**
- `internal/shedadapters/doc.go`

**After:**
- `33-shedadapters-cap-rules`

**Intent:** Move the Bouncer's settle, clear and re-entry branch and its judge verdict mapping into staged pure functions (D2), in `internal/shedadapters/bouncerentryrules.go` (new), staged as card 33's functions are; neither makes a gate, verify-tree, git or file call.

`decideEntry`, for `settledEntry`: with no `Subject` seam, clear; read the settle record, then, when one exists, whether it is live: a live record starts a new generation from it and one that is not live replays;
with no settle record, read the generation record: none, or one with no judge subject, clears; read the live subject through the `Subject` seam: none clears;
compare it with the judged subject: unchanged harvests, changed starts a new generation from the record's judge base and time.
`settledEntry` keeps its signature, its errors and its `entry` constants, and returns the action the step names.

`decideJudgeEnd`, for the tail of `judgeCall` after the pass is recorded: a recorded verdict on disk settles through `settleUnlessRefused`, whatever the run reported;
a failed run returns its wrapped error; a died or API-error outcome returns the infrastructure failure; any other outcome than done degrades as incomplete; a done run with no parseable verdict degrades as unparsed.
`cancelErr` stays on the arms that read it today.

`decideSettleVerdict`, for `settle` and the `unearnedCircling` it calls: a CONVERGED verdict settles to Done; a CONTINUE goes to `settleUnconverged`;
a CIRCLING verdict reads the round's decision file, and stands when that read fails or a decision exists;
otherwise it narrows to CONTINUE, with the reason, below `CirclingCheckpoint`; at or past the checkpoint it reads the circling evidence and narrows to CONTINUE when no gating finding is open in this round and an earlier one, else stands and goes to `settleUnconverged`.
`unearnedCircling` keeps its reads and returns the reason the step names; `settle` keeps its verdict-file read, its degrades, its warning and its converged effects in their order.

The three tests are `tier0` tables, `t.Parallel`, about 0.1 seconds each in one `tier0` run; each row builds its fact struct and asserts the step, one row per step.

`internal/shedadapters/bouncer.go` ends at or under its `fileLengthRatchet` entry as card 33 leaves it, at most 2272:
the ordered rule lists of the doc comments of `settledEntry` and `unearnedCircling` move to the decide functions, and those lines, with the branch conditions, pay for the ask-and-act loops.
The entry is lowered to the file's new `wc -l` only when the file shrank.

**ImpactSummary:** Bouncer methods call new pure functions between unchanged reads; entry actions and judge outcomes are unchanged; no ratchet entry rises.
