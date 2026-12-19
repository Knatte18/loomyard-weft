# Card 26 — loomshed-rework-rule

**Create:**
- `internal/loomshed/reworkrules.go`
- `plan:internal/loomshed#liveRound` -> `func liveRound(rounds []committedRound, firstCard int) (roundRecord, bool)`
- `plan:internal/loomshed#TestLiveRound` -> `func TestLiveRound(t *testing.T)`

**Edit:**
- `internal/loomshed#PlanReviewSkippable`

**Uses:**
- `internal/loomshed/doc.go`

**After:**
- `24-loomshed-rig`

**Intent:** Move the PR-rework round and generation choice into a pure function (D2).

`internal/loomshed/reworkrules.go` (new) declares `liveRound`: the live generation's round is, among the committed rounds, the highest-numbered one whose record's first card equals the plan's first card,
a first card below 1 reading as 1.
It returns that round's record and whether one exists, and makes no file call.

`PlanReviewSkippable` keeps its reads in their order, the amendment stat, the committed plan and the committed rounds,
then calls `liveRound` where the loop stands and keeps its exempt-class check and its working-tree parse after it.

`TestLiveRound` is a `tier0` table, `t.Parallel`, about 0.05 seconds in one `tier0` run.
Rows: the highest matching round wins over a lower one; a higher round of another first card is passed over; no round matches; a zero first card matches rounds recorded with a first card of one.

**ImpactSummary:** One exported function calls a new pure function; its reads, errors and answers are unchanged.
