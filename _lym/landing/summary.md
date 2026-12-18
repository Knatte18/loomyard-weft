# Cost findings: show the margin, skip loaded-host CPU, name test edits

Runs kept stopping on CPU-seconds cost baselines that read like host noise.
A finding printed figures that looked equal, such as `CPU seconds 3.5 over a baseline of 2.3 and 3.5 allowed`.
A re-run on a host busy with other gate runs confirmed the rise regardless of that load.
And the stop gave no hint whether the change had touched the tests of the package it named.

Closes #492
Closes #493

## What changes

- **The figures in a cost finding no longer read as equal.**
  `gateslot.RisesText` gives each rise the fewest decimals at which the measured value and its allowance differ, and states the margin.
  The example above now reads `CPU seconds 3.46, 0.01 past the 3.45 a baseline of 2.30 allows`.
  Whole counts still print without a fraction.
  The finding line, the re-run notice and the untouched notice all use this text.
- **A CPU rise confirmed only on a loaded host makes no finding.**
  The time budget already treats a time as unconfirmed when its re-run ran on this machine while other work kept half its CPU time busy.
  The cost ratchet now applies the same rule to CPU seconds:
  such a rise passes with a notice line naming the busy share,
  the run record keeps it under a new `cost_unconfirmed` list,
  and the run's pass is not carried.
  Count rises (processes, git calls, tmux servers, sleep seconds) are judged as before,
  and so is a CPU rise whose re-run ran on another machine.
- **The budget line names the packages whose tests the change edits.**
  The budget line that closes a call now carries a `tests changed:` clause.
  The clause lists the packages of its findings whose directory holds a test file the change touches,
  as the language table's test-file patterns define one, or `none`.
  `gateslot.FindBudgetFindings` returns a `BudgetLineFacts` with that clause.
  `verifytree.Result` carries it as `BudgetTestsChanged`, and `BudgetStop` adds it to every budget-only stop.
  The landing stop after a parent merge therefore says, for example,
  `...: example.com/m/a; the change under test edits no test file of them`.
  A line without the clause, as an older binary writes it, still parses, and the stop then says nothing about tests.

## Design decisions

- Two of the requested behaviours were already in place, so this change leaves them as they are.
  A touched package past its cost baseline already runs once more alone, together with any package over its time budget,
  and it is a finding only when the re-run is past the baseline too.
  A time or cost overrun on a package the change does not touch has been a notice rather than a stop.
  "Touched" means the package's directory holds a file in the diff from the merge base with the parent branch.
  After a parent merge, that diff is the run's own change.
- The requested tolerance or median for the CPU baseline is the loaded-host rule above, not new sampling.
  The archived logs show the remaining stops on touched packages whose CPU rise persisted in a re-run on a busy host.
  Skipping such a rise uses the busy-share probe and threshold (`loadedHostBusyShare`) that the time budget already relies on.
  It adds no extra runs.
- "Tests changed" is decided per package directory with `langtable.Table.IsAnyTestFile`, so no file-name pattern is hard-coded.
  The stop states this as a fact and draws no conclusion from it.
  A rise can come from production code that the change edited.

## To check by hand

None of this has run against a live hub's gate.
Once a call on a loaded host lands, check that its stderr shows the new unconfirmed CPU notice and the `tests changed:` clause on the budget line.

## Merge danger

**Door:** two-way
**Blast radius:** gate
