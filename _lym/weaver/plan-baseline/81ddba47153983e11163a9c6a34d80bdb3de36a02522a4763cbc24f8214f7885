# Card 28 — loomshed-redfirst-rules

**Create:**
- `internal/loomshed/redfirstrules.go`
- `plan:internal/loomshed#redFirstExemptFacts` -> `type redFirstExemptFacts struct`
- `plan:internal/loomshed#redFirstExemptStep` -> `type redFirstExemptStep int`
- `plan:internal/loomshed#decideRedFirstExempt` -> `func decideRedFirstExempt(facts redFirstExemptFacts) redFirstExemptStep`
- `plan:internal/loomshed#redFirstRunFacts` -> `type redFirstRunFacts struct`
- `plan:internal/loomshed#redFirstRunVerdict` -> `type redFirstRunVerdict int`
- `plan:internal/loomshed#decideRedFirstRun` -> `func decideRedFirstRun(facts redFirstRunFacts) redFirstRunVerdict`
- `plan:internal/loomshed#redFirstRunFactsOf` -> `func redFirstRunFactsOf(res verifytree.Result) redFirstRunFacts`
- `plan:internal/loomshed#redFirstRunVerdict.terminal` -> `func (v redFirstRunVerdict) terminal() bool`
- `plan:internal/loomshed#TestDecideRedFirstExempt` -> `func TestDecideRedFirstExempt(t *testing.T)`
- `plan:internal/loomshed#TestDecideRedFirstRun` -> `func TestDecideRedFirstRun(t *testing.T)`

**Edit:**
- `internal/loomshed#redFirstGate.exempt`
- `internal/loomshed#redFirstGate.verify` -> `func (g *redFirstGate) verify() (verifytree.Result, redFirstRunVerdict, *shuttleengine.GateResult, error)`
- `internal/loomshed#redFirstGate.arrival`
- `internal/loomshed#redFirstGate.final`
- `internal/loomshed#redFirstFailure`

**Delete:**
- `internal/loomshed#holdsForCommitOrRecord`

**Uses:**
- `internal/loomshed/doc.go`

**After:**
- `24-loomshed-rig`

**Intent:** Move the red-first gate's verdict per label, record and exit code into pure functions (D2), so its per-label, record and exit-code cases become `tier0` rows.

`internal/loomshed/redfirstrules.go` (new) declares the two decide functions and `redFirstRunFactsOf`;
none makes a gate, verify-tree, git or file call.

`decideRedFirstExempt` is staged over what `exempt` has read so far:
whether the entry's labels hold the bug label; once read, whether an added entry of the decision record lifts the check, as `gateslot.LiftsRedFirst` answers it for each title;
whether a merge-base reader is wired; and, once read, whether the diff from the merge base changes only prose, as `gateslot.ProseOnly` answers it.
It answers: exempt, as no bug label; read the record; exempt, as the record lifts the check; not exempt, as no merge base is wired; read the diff; exempt, as prose only; or not exempt.
`exempt` reads the labels, asks, reads and parses the record only when told to, asks again, reads the merge base and the changed paths only when told to, and asks again,
each read in the order and on the branch it has at the merge base; its log lines and errors stay.

`decideRedFirstRun` maps a run's status, exit code, time-out and unjudged marks,
which `redFirstRunFactsOf` copies from a `verifytree.Result` into `redFirstRunFacts`, onto one verdict value.
Passed and skipped pass; a dirty tree is dirty; the unjudged exit of a run that neither timed out nor stayed unjudged passes.
A failed run takes one value per arm of `redFirstFailure`, read in that function's order:
timed out; unjudged; green exit, for `gateslot.RedFirstGreenExit`;
hold, for the no-test exit, the rule `holdsForCommitOrRecord` holds today; and other exit, for any other code.
The verdict's `terminal` method answers true for timed out, unjudged and other exit, and false for every other value.
`redFirstFailure` calls `decideRedFirstRun` over its result, sets `Terminal` from `terminal` and switches on the value to choose the findings text.
Its signature and its text stay, so `final` on a held tree takes the same path.
`holdsForCommitOrRecord` is deleted: its one caller, `arrival`, reads the hold value from the verdict `verify` returns
beside the result, at the same point, and passes every other failed value to `redFirstFailure`.
`verify` runs `verifytree.Verify` as today and builds its results from the verdict.
`final` maps a hold verdict to `redFirstFailure`, as it does every other failed value, as today.

Both tests sit in a new `tier0` file, `internal/loomshed/redfirstrules_test.go`, never in `internal/loomshed/redfirstgate_test.go`, which holds `tier1` tests.
Both are `tier0` tables, `t.Parallel`, about 0.05 seconds each in one `tier0` run, and hold the cases of `TestRedFirstGate_VerdictPerLabelRecordAndExitCode` that need no git:
`TestDecideRedFirstExempt` rows: no bug label; a bug label with a record whose added entry lifts the check; a record that lifts nothing with no merge base wired; a prose-only diff; a diff with code.
`gateslot.LiftsRedFirst`'s spellings are that package's own answer, so one lifting row stands for them.
Each `TestDecideRedFirstRun` row asserts the value `decideRedFirstRun` answers and that value's `terminal`.
`TestDecideRedFirstRun` rows: passed; skipped; dirty; the unjudged exit, 5, which passes;
a failed run exiting 3 is green exit, one exiting any other code is other exit,
and one exiting 4, the no-test exit, is hold;
a failed run exiting 4 or 5 that timed out is timed out;
one exiting 4 or 5 that stayed unjudged, and a runner crash, are unjudged.
The `tier1` red-first table of the gate-flows card keeps only the cases that need real git.

**ImpactSummary:** The red-first gate's methods and `redFirstFailure` call new pure functions; its reads, logs, holds and results are unchanged.
