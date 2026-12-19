# Card 25 — loomshed-await-rule

**Create:**
- `internal/loomshed/dependencyrules.go`
- `plan:internal/loomshed#awaitFacts` -> `type awaitFacts struct`
- `plan:internal/loomshed#awaitStep` -> `type awaitStep int`
- `plan:internal/loomshed#decideAwait` -> `func decideAwait(facts awaitFacts) awaitStep`
- `plan:internal/loomshed#TestDecideAwait` -> `func TestDecideAwait(t *testing.T)`

**Edit:**
- `internal/loomshed#dependencyAwait.Call`

**Uses:**
- `internal/loomshed/doc.go`

**After:**
- `24-loomshed-rig`

**Intent:** Move the dependency-await row's park, merge, resume and stuck choice into a pure, staged function (D2).

`internal/loomshed/dependencyrules.go` (new) declares `awaitFacts`, `awaitStep` with its named constants, and `decideAwait`.
`awaitFacts` carries what `Call` has read so far, each read with a flag saying it ran:
whether the plan-ahead record was found and is settled, the row's phase and the record's verdict;
once read, whether the plan was amended; whether the record holds a merged tip; once read, how many dependencies are pending;
and, once the parent merge ran, whether it ended on a pause, failed, or gave a Stuck reason.
`decideAwait` answers the next step: done; read the amendment; reroute; clear the ahead-of mark; read the pending dependencies; park;
merge the parent; halt on the pause; fail on the merge error; stuck on the merge's reason; mark the merged tip; realign; or settle the record.
It makes no gate, verify-tree, git or file call.

`Call` reads the record first, as today, then asks `decideAwait`, makes the read or effect its answer names, records the result in the facts and asks again, until a step ends the call.
Each read and effect runs on the branch and in the order it runs at the merge base:
the amendment is read only for a found, settled record in the after-plan phase;
`Pending` is read only while no merged tip is recorded; the park mark, the unpark, `MergeParent`, the merged-tip mark, `AlignTip`, `SetAheadOf` and the settle mark keep their order.
`realign` keeps its own steps.

`TestDecideAwait` is a `tier0` table, `t.Parallel`, about 0.1 seconds in one `tier0` run.
Each row builds `awaitFacts` and asserts the step: one row per step, the before-plan phase with a non-wait verdict, and the after-plan phase both settled with an amendment and without.

**ImpactSummary:** One producer method calls a new pure function between its reads; the record, the commits and the outcome of every pass are unchanged.
