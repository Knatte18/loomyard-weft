# Check each Go test package against a time budget per test run

A Go test package that runs for minutes slows every test run that holds it, and nothing stopped one from growing.
`lym gate test` now measures each package's time in every `go-json` tier run and holds it to a budget.
A slow package fails only the change that touches it.

## What changes

- **Config.** Two new guard keys in `gate.yaml`:
  `package_budget_sec`, the default budget of one package in one tier run (60 in the template, 0 turns the check off),
  and `package_budget_exempt`, a list of `{package, budget_sec}` entries giving a package a higher budget of its own.
  An exemption is a ceiling, not a lift: the package still fails past it.
  Loading refuses a negative budget and a package listed twice.
  It drops an entry whose budget is not above the default, with a warning that the entry can go.
  `Config.PackageBudget` returns a package's budget.
- **Measurement.** The `go-json` counter sums each package's closing `pass` `Elapsed` over all of the run's commands,
  so a build adds nothing and a tier split over several commands is summed.
  A package whose output says `(cached)` is unmeasured; a failed or killed package is not judged.
  The counter also keeps each top-level test's time.
- **Judgment** (`internal/gatecli/budget.go`), on the run whose verdict stands, after any environment rerun:
  - A package over its budget that the change does not touch passes with a notice line.
    The change is the diff from the merge base with the parent branch, mapped to the owning package directory,
    so a `testdata` file counts for the package above it.
  - The touched packages over their budget run once more together, alone, with the test cache off,
    keeping the run's args, filters and skips, under their own tier timeout.
    The lower of the two times counts.
    A re-run that is stopped (timeout, shortage, crash, memory stop, process cap, cancel) judges nothing,
    and the first time stands.
    A test that fails in the re-run fails the call as a failure of its own.
  - A touched package still over is a budget finding.
    It fails the run, as a budget-only result when nothing else failed it.
    Its line (`gateslot.BudgetFindingLine`) names the package, both times with their hosts, the budget and its source,
    and the five slowest top-level tests of the time that counted.
    The way forward is to cut the package's tests; it never names the exemption key.
    The line joins the run's causes in the failure report.
    `WithoutBudgetLines` drops it, so a fixer handed the report never sees it.
  - A call holding a finding closes with `gateslot.BudgetLine`, which `FindBudgetFindings` reads,
    stating whether other failures stand.
- **Run record.** New fields `budget_findings`, `budget_notices` and `budget_rerun`.
  The re-run's launches go in `budget_rerun`, never `launches`, and the re-run writes no record of its own.
- **Droppable exemptions.** A `finalize` call over the whole tree, with neither `--diff` nor `--tier0-base`,
  notices an exempt package measured within the default budget.
  `lym gate report` lists those packages after its rows as `droppable_exemptions`, with the newest such time.
- Not checked: `--copies` calls, temp-checkout runs, carried tiers, vet runs and `vstest` tiers.
- Docs: the gate package doc, `internal/gateslot/doc.go`, the template comments,
  `pattern/PATTERN-test-speed.md` and its `PATTERN.md` entry.

## Rollout: seed the exemptions right after the rebuild

Right after the hub's binary is rebuilt with this change, in the same turn and from the prime worktree,
set `gate.package_budget_exempt` in the hub layer.
Add one entry for every package that the newest `finalize` tier-run records of scope form `all` show over 60 s,
each with a ceiling taken from those records:

```
lym config gate --set 'package_budget_exempt=[{package: <import path>, budget_sec: <N>}, ...]'
```

Until the seed is in, a run that touches such a package can fail.
Until every machine of the hub runs the new binary, an older one warns on the unknown key and suggests
`lym config reconcile --layer default --apply`.
Do not run that in this window: it would remove the key from the hub layer.

## Design decisions

- **A farm run's budget re-run takes this machine's slots, not the farm lease.**
  The intended design kept the farm lease until the re-run ended.
  `FarmLease.Run` closes the connection once its one run ends, and the farm protocol carries one run per lease,
  so the lease cannot host a second run without a protocol change on both ends.
  The farm path instead releases the farm lease and runs the re-run under the tier's own local slots.
  This is the route the farm's local rerun already takes, through the same tier holder, so it adds no new kind of slot holder.
  The second time's host is then this machine, and the finding names each host.
  A failure to take the slots counts as a stopped re-run, so the first time stands.
- **A re-run needs a command that takes targets.**
  A tier whose command holds neither `{targets}` nor `{test_targets}` cannot run one package alone.
  Its touched package keeps its first time, and the finding says why.
- **The tier0 judgment test drives the real counter and `checkBudget` with a stand-in re-runner.**
  It covers re-run under and over, a stopped re-run, a re-run with a failing test, an untouched package summed over two commands,
  a cached and a failed package, and the droppable notice in an un-narrowed `finalize` call, a narrowed one and another key's call.
  The tier1 test drives a real `go test` tier on a forged hub with a pair branch.

## Merge danger

**Door:** one-way
**Blast radius:** gate
