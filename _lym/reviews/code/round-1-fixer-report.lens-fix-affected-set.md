```yaml
lens: fix-affected-set
outcome: reported
```

Fork task: rerun F1's set search (sessions a row spawns that leave `RowName` unset). It found no findings.

- **Direct spec sites:** I listed every non-test `shuttleengine.Spec{` literal. The ones that leave `RowName` empty are sessions no row spawns, or probe-only specs.
  - **No row:** the orchestrator, operator, sampler, intake, dobby tidy and describe, arbiter, driver, `shuttle open` and `shuttle run` sessions, and the tackler prompt spec (the summary says the tackler takes its row from the driver's state).
  - **Probe-only:** the bouncer's `awaitLiveJudge` and `awaitLiveSeed` probes (`bouncer.go:983,1011`) launch nothing.
  - **Fixed:** `prsession.go`, `mergeresolve/spec.go` and `frictionengine/spec.go` now set it.
  - **Already set:** the bouncer's other specs, `bouncerverify.go`, `gatefixer/spawn.go`, and the webster and weaver specs.
- **Seat tables:** I checked every file with `ConfigRole:` or `Segment:` but no `RowName`.
  - **Tables that set it:** the landing fixer, fix review, ahead-align and Describe tables are fixed up by their callers (`fixerrun.go:197`, `fixreview.go:225`, `aheadalign.go:310`).
  - **Seats that inherit it:** the Describe-review seat (`describereview.go:114`) and the burler assist seat (`assist.go:123`) are seats inside tables, so `Table.RowName` reaches them.
  - **Not confirmed:** I did not read `describe.go` to confirm `DescribeTable` is wrapped by the multi-LLM producer. The change description lists the describe row as covered through it.
- **`newResolver` callers:** `finalize.go`, `parentalign.go` and `parentmerge.go` are the only callers outside the tests, and all three now pass a row name. `MergeParent` is called from `entries_dependencyawait.go:83` with `row.Name`.

Calls made (Bash/Read):
1. Bash grep of `shuttleengine.Spec{` and `RowName` file lists, to enumerate all spawn sites.
2. Bash grep of the bouncer files, to see which bouncer specs carry `RowName`.
3. Read `bouncer.go:978-1022`, to confirm the two unset specs are probe-only.
4. Bash loop listing files with `ConfigRole:` or `Segment:` but no `RowName`, to find candidate gaps.
5. Bash grep of the candidate files' spec and table sites, since my context lacked them.
6. Bash greps of `describereview.go`, `assist.go` and the `RowName` assignments in landingshed, to confirm the table-level fill-in.

No throwaway repositories created.
