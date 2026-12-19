# Card 28 — loomshed-redfirst-rules

**Create:**
- `internal/loomshed/redfirstrules.go`
- `plan:internal/loomshed#redFirstExemptFacts` -> `type redFirstExemptFacts struct`
- `plan:internal/loomshed#redFirstExemptStep` -> `type redFirstExemptStep int`
- `plan:internal/loomshed#decideRedFirstExempt` -> `func decideRedFirstExempt(facts redFirstExemptFacts) redFirstExemptStep`
- `plan:internal/loomshed#redFirstRunFacts` -> `type redFirstRunFacts struct`
- `plan:internal/loomshed#redFirstRunVerdict` -> `type redFirstRunVerdict int`
- `plan:internal/loomshed#decideRedFirstRun` -> `func decideRedFirstRun(facts redFirstRunFacts) redFirstRunVerdict`
- `plan:internal/loomshed#TestDecideRedFirstExempt` -> `func TestDecideRedFirstExempt(t *testing.T)`
- `plan:internal/loomshed#TestDecideRedFirstRun` -> `func TestDecideRedFirstRun(t *testing.T)`

**Edit:**
- `internal/loomshed#redFirstGate.exempt`
- `internal/loomshed#redFirstGate.verify`
- `internal/loomshed#redFirstGate.arrival`

**Delete:**
- `internal/loomshed#holdsForCommitOrRecord`

**Uses:**
- `internal/loomshed/doc.go`

**After:**
- `24-loomshed-rig`

**Intent:** Move the red-first gate's verdict per label, record and exit code into pure functions (D2), so its per-label, record and exit-code cases become `tier0` rows.

`internal/loomshed/redfirstrules.go` (new) declares the two functions; neither makes a gate, verify-tree, git or file call.

`decideRedFirstExempt` is staged over what `exempt` has read so far:
whether the entry's labels hold the bug label; once read, whether an added entry of the decision record lifts the check, as `gateslot.LiftsRedFirst` answers it for each title;
whether a merge-base reader is wired; and, once read, whether the diff from the merge base changes only prose, as `gateslot.ProseOnly` answers it.
It answers: exempt, as no bug label; read the record; exempt, as the record lifts the check; not exempt, as no merge base is wired; read the diff; exempt, as prose only; or not exempt.
`exempt` reads the labels, asks, reads and parses the record only when told to, asks again, reads the merge base and the changed paths only when told to, and asks again,
each read in the order and on the branch it has at the merge base; its log lines and errors stay.

`decideRedFirstRun` maps a run's status, exit code, time-out and unjudged marks, copied by `verify` from `verifytree.Result` into `redFirstRunFacts`, onto passed, dirty, hold or failed:
passed and skipped pass; a dirty tree is dirty; the unjudged exit of a run that neither timed out nor stayed unjudged passes;
a failed run holds when it neither timed out nor stayed unjudged and exited with the no-test exit, the rule `holdsForCommitOrRecord` holds today; anything else fails.
`holdsForCommitOrRecord` is deleted: its one caller, `arrival`, reads the hold from the verdict `verify` returns beside the result, at the same point, and its hold and failure arms run as today.
`verify` runs `verifytree.Verify` as today and builds its results from the verdict.

Both tests are `tier0` tables, `t.Parallel`, about 0.05 seconds each in one `tier0` run, and hold the cases of `TestRedFirstGate_VerdictPerLabelRecordAndExitCode` that need no git:
`TestDecideRedFirstExempt` rows: no bug label; a bug label with a record whose added entry lifts the check; a record that lifts nothing with no merge base wired; a prose-only diff; a diff with code.
`gateslot.LiftsRedFirst`'s spellings are that package's own answer, so one lifting row stands for them.
`TestDecideRedFirstRun` rows: passed; skipped; dirty; the unjudged exit; the unjudged exit of a timed-out run;
and for a failed run, each exit code the deleted test held, 3, 4 and 5, the no-test exit among them holding and the others failing, a timed-out run, an unjudged run and a runner crash, each failing.
The `tier1` red-first table of the gate-flows card keeps only the cases that need real git.

**ImpactSummary:** Two methods of the red-first gate call new pure functions; its reads, logs, holds and results are unchanged.
