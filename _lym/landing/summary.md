# A budget-only verify result is never rerun, bisected or given a fixer

A verify result whose only failures are test packages over their time budget is now its own verdict class.
Every site that reads `verifytree.Result` halts on it with the over-budget packages and the way forward of cutting their tests, instead of rerunning it, bisecting it or spawning a fixer.
Cutting a package's tests to meet a time is a design call for the writer;
a cold fixer told only to make the verify pass would delete tests or coverage to get there.

## What changes

- `gateslot.FindBudgetFindings` reads the budget line: `budget findings: <packages joined by ", ">; other failures: none|stand; way forward: ...`.
  The renderer of that line ships separately; a second clause naming neither word reads as standing, so a malformed line never hides a failure.
- `verifytree.Result` gains `BudgetFindings` and `OtherFailuresStand`, read from a failed command's log beside the existing crash and memory pressure lines.
  `BudgetOnly`, `BudgetStop` and `BudgetAdvice` mirror the unjudged predicate and its wording,
  and `CarriedBudget` turns a mixed first result into a budget-only one.
- `verifytree.RemovePass` drops one command's verified-tree entry.
- Sites that halt on a budget-only result:
  - the landing verify, as Parent-Align and Finalize run it: its check, its flaky rerun, its landing failure record and the merge fixer's per-turn check;
  - the pr-review gate;
  - the queue-batch chain gate and its bisection;
  - Webster's verify gate and `lym webster verify`;
  - Weaver's plan-level verify and batch gate;
  - the darn and burler row gates, whose result turns `Terminal`;
  - the card fixer of a detached agent gate call.
- The queue-batch Finalize gives up its batch on a budget-only chain or bisection result, with no failed outcome set on any run.
  A budget is judged over one run's own touched set, so the chain's result blames no run; each run then lands alone through its own gate.
- A mixed result, budget findings beside a test or other failure, takes the existing path.
  At the landing verify's flaky rerun, Webster's verify gate and Weaver's plan-level verify, a rerun that passes is no longer a pass.
  The site returns the first result's budget findings alone, on the first result's log, and halts.
  When that rerun was the whole verify command, its pass wrote a verified-tree entry, which would make a resume skip the verify.
  So the site drops that entry first: always at Webster and Weaver, and at the landing verify when its rerun fell back from the failed tests alone to the whole command.

## Design decisions

- The landing gate's `check` and `checkHead` return a `halting` flag in place of `unjudged`, covering both classes.
  The merge fixer's `unjudged` end is renamed `gate-halt` for the same reason.
  Its value only reaches logs and the halt reason, which is the landing gate's own.
- The card fixer writes its report without the budget line (`gateslot.WithoutBudgetLines`), so a fixer handed test failures beside budget findings never acts on the findings.
  The landing fixer reads the landing failure record and Webster's and Weaver's fixers read parsed test failures, so neither sees the budget line.
- The budget-only way forward sends the run back to its writer to cut the named packages' tests under `PATTERN-test-speed`.
  It names no exemption key, since the run's own agent cannot set one.
- The pr-review gate halts on a budget-only result rather than mailing it to the review session, as it does for a runner crash.

## Tests

- `verifytree`: the crash-line table gains a budget-only and a mixed row;
  the per-command record test shows a removed entry makes the next `Verify` of that command run instead of skip, with the other entries kept.
- `landingshed`: the verdict table gains budget-only and mixed rows.
  The rerun table covers four cases:
  a budget-only first result not rerun;
  a mixed result whose failed tests pass alone, halting on the first log with nothing dropped;
  a mixed result whose whole command passes again, halting on the first log and dropping the entry;
  a mixed result whose rerun fails again, taking the existing path.
  The merge fixer's table gains a budget-only turn.
- `loomcli`: `TestFinalizeQueue_BisectsAFailedBatch` gains a budget-only chain gate that gives up the batch with no bisection and no fixer, after which the leader lands alone and the waiting runs keep no outcome.
- `websterengine`: the terminal-failure test covers budget-only on the first run and the rerun, and a mixed result whose rerun passes, which drops the entry.
- `weaverengine`: `TestRun` gains a budget-only verify and a mixed verify whose rerun passes, each stopping the row with no fixer.
- `loomshed`, `gatecli`, `gateslot`: findings wording, the card fixer spawning none and its report leaving the line out, and the line's finder.

## Merge danger

**Door:** two-way
**Blast radius:** landing
