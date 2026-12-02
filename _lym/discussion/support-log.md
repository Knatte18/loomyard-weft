# Support log — test-package-time-budget

## Interview

### Turn 1 — exploration (autonomous)

Two exploration subagents read the gate's timing and config paths.
Findings: the `go-json` counter records each package's `elapsed_seconds` per tier run in the gate run record, on farm runs too, with the host;
per-test times are parsed but not kept; no per-package or per-test time limit exists;
the gate module is hub-wide and its time-like keys are classified `Guard`;
a cached package reports an elapsed near zero;
several gate slots run at once on a machine, so a package's wall time varies with load.
The closest precedent is `plan_tier0_budget_sec`, a plan-review budget, not a gate check.
`chase-idle-gate-overrun` uses "budget" for a gate call's own wall time, so the new keys say `package_budget` to keep the two apart.

### Turn 2 — design picks (autonomous, no operator)

Settled by auto-pick, each in the question ledger: where the budget and exemptions live (hub gate config), how time is measured stably (lower of the run and one re-run, only a touched package re-run or failed), what an exemption is (a ceiling), how an exemption is dropped (a notice, applied by the orch), farm host speed (no scale), and that a budget-only failure never reaches a cold fixer.

### Turn 3 — lens review

All six lens forks returned; reports are in the `support-log.lens-<lens>.md` files.

- interactions 1 / bound-breaker 3: untouched packages re-run for nothing — fixed, D3 re-runs only touched over-budget packages.
- interactions 2 / existing-paths 2 / walkthrough 3 / bound-breaker 2: budget failure reaches cold fixers at row gates, no end state at Finalize — fixed, D4 makes budget-only its own verdict class seen by `verifytree.Verify`, the fixers and the landing verify, and row gates halt on it.
- existing-paths 1 / walkthrough 3: Finalize flaky rerun clears the budget failure — fixed, D4 prints it as no failed test and the flaky rerun skips it.
- bound-breaker 3 (second part): verifytree's rerun repeats the measurement — fixed in D4, no rerun of a budget-only result.
- interactions 3: re-run's own run record — fixed, D3 says it writes none.
- interactions 4 / walkthrough 5 / bound-breaker 8: re-run selection — fixed, D3 keeps the first run's selection.
- interactions 5: which measurement's slowest tests — fixed in D4.
- interactions 6: re-run timeout and killed re-run — fixed in D3.
- existing-paths 3: `--copies` load — fixed, D2 skips copies calls.
- existing-paths 4 / bound-breaker 6 / walkthrough 7: seed lost to a reconcile before the rebuild — fixed, D6 seeds right after the rebuild with its window bounded.
- existing-paths 5: two rerun kinds — fixed, D3 orders them and the gate doc criterion names it.
- existing-paths 6: carried runs skip the check — fixed, D2 states it as a bound.
- walkthrough 1 / bound-breaker 1: droppable notice from a lower-tier or `//lym:only`-holding call — fixed, D5 reports only from the `finalize` key.
- walkthrough 2 / bound-breaker 5: cached package reads 0 s — fixed, D2 has the counter detect `(cached)`.
- walkthrough 4: import-path dots in map keys — fixed, D1 makes the exemptions a list.
- walkthrough 6: `testdata` changes — fixed, D3 counts non-package subdirectories.
- bound-breaker 4: raising the default stops the gate — fixed, D1 warns and ignores rather than refuses.
- bound-breaker 7: re-run may trip the overrun chase — rejected: the added time is bounded by D3 and shows as gate time like any slow package.
- board-scope 1: `finalize-tier2-no-cache` may split the call — fixed, D2 sums events over commands, and an open risk names the run.
- board-scope 2: departure from "exempt" — fixed, D1's rationale names it.
- board-scope 3: `gate-filter-report-fixes` overlap — fixed, open risk added.
- leanness 1: notes repeat `relevant.md` — fixed, section cut.
- leanness 2: chase naming bullet — fixed, moved to Turn 1.
- leanness 3: farm constraint restates D3 — fixed, cut.
- leanness 4: auto-mode assumptions repeat decisions — fixed, kept only the two not stated elsewhere.
- leanness 5: hub-write rationale stated twice — fixed, kept in D1.
- leanness 6: Scope restates decisions — fixed, In list shortened to one line.
- leanness 7: open risk repeats D6 — fixed, folded into D6.
- leanness 8: `Review:` ordering — fixed.
- leanness 9: lens spawned alone — rejected: all six were spawned in one message.

## Rejected alternatives

- **Exemptions as a tracked file or a marker in the package's own code**, so a cutting task's diff drops them.
  Rejected: a run could then raise or add its own exemption to pass the check; the hub-wide gate module refuses a task session's write, which is the guard the check needs.
- **Exemption lifting the check entirely**, as the entry words it.
  Rejected: an exempt package could keep growing, which is the fault the task exists to stop; a ceiling keeps the entry's intent.
- **Exemptions as a map keyed by import path.**
  Rejected: config key paths are dotted, and import paths hold dots.
- **Failing on one measurement.**
  Rejected: wall time varies with the other gate slots and agents on the machine, so a run would fail on load it did not cause.
- **Failing or re-running every package over budget, touched or not.**
  Rejected: a run would fail for another run's landing or for load, with nothing in its own diff to cut, and untouched re-runs cost gate time for notices only.
- **Droppable notices from any `all`-scope key.**
  Rejected: a key over fewer tiers, or one holding back `//lym:only` tests, measures less than the Finalize figure the ceiling comes from.
- **Seeding the exemptions before the rebuild.**
  Rejected: the older `lym` names a reconcile that removes the unknown key.
- **A per-host speed scale in the machine layer.**
  Rejected for now as YAGNI: no measurement shows the farm host slower, and the findings name each measurement's host.
- **Measuring CPU time instead of wall time.**
  Rejected: `go test -json` reports wall time only, and the operator's aim is wall time.
- **A template default of 0 (off) so the hub opts in.**
  Rejected: the entry asks for 60 s by default; D6 seeds the exemptions as the check goes live instead.
- **A `lym gate report --packages` view of per-package times.**
  Rejected as beyond the entry; the run records already hold the figures the orch seeds from.

## Review rounds

_No rounds yet._

## Question ledger

- Q1 (resolved, auto-pick): where do the budget and exemptions live? Hub-wide gate config, `Guard` keys — a run cannot loosen its own check.
- Q2 (resolved, auto-pick): how is time measured stably enough to gate on? The package's uncached test-binary elapsed per tier run; a touched over-budget package is re-run once and the lower time counts; only a touched package fails.
- Q3 (resolved, auto-pick): what is an exemption? A per-package ceiling above the default, in a list.
- Q4 (resolved, auto-pick): how is an exemption dropped? A `finalize` call that measures it under the default prints and records a droppable notice, `lym gate report` lists it, and the orch drops it in the hub layer.
- Q5 (resolved, auto-pick): a farm host's speed? No scale; the host of each measurement is named.
- Q6 (resolved, auto-pick): who handles a budget failure? An agent's own call gets it back; a row gate halts for the parent; never a cold fixer or a rerun.
- Q7 (resolved, auto-pick): how does the check go live without failing runs on packages already over? The orch seeds the exemptions right after the rebuild, in the same turn.
