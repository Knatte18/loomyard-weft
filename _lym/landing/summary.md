# Stop a busy host's CPU time from failing the test cost baseline

Test runs stopped on CPU cost findings that looked like host load,
and the message gave no help in telling that apart from a real rise.
A rise printed as `3.5 over a baseline of 2.3 and 3.5 allowed`, and nothing said whether the change had edited the package's tests.

What changes:

- A CPU time still past its allowance in a re-run on the machine running the tests no longer fails the run
  when other work kept at least half that machine's CPU time busy around the re-run.
  This holds even when the first run was on another machine.
  It passes with a notice, the run record lists it under `cost_unconfirmed`, and the run's pass is not carried.
  Time budgets already worked this way.
- A CPU rise whose re-run lands on another machine is now judged against that machine's CPU baseline of the package.
  It stands unjudged only when that machine has none.
- A cost rise prints as `CPU seconds 3.46, 0.01 past the 3.45 a baseline of 2.30 allows`,
  with enough decimals that the measured and allowed figures differ.
- The budget line gains a `tests changed:` clause, naming the packages of its findings whose test or fixture files
  the change edits, or `none`.
  A stop on budget findings alone repeats it.
- When a re-run clears only some of a package's rises, the cleared ones still get their notice.

A touched package past its cost baseline was already re-run once before it failed,
and a package the change does not touch already got a notice and no failure.
Both stay as they are.

## Design decisions

- The busy-host exception covers CPU time only.
  Count rises (processes, git calls, tmux servers, sleep seconds) that repeat still fail on a loaded host.
- Only a re-run on the machine running the tests has a measured load,
  so a rise repeated by a re-run elsewhere is never excused as load.
- There is no median over several samples and no change to `package_cpu_factor`.
- Wall-time budgets are judged as before, so a package just over its budget in both runs on a quiet host still fails.
- A touched package is one with any changed file, so a comment-only edit still counts.

## To check by hand

- A CPU rise first measured on another machine and repeated by a re-run on a busy local one should pass unconfirmed
  when the local machine has a CPU baseline of the package (`confirmed` in `internal/gatecli/ratchet.go`).
  No test combines the two.
- The comments in `ratchet.go`, `budgetdoc.go` and `internal/gateslot/template.yaml` limit the busy-host exception
  to a re-run on the same machine, which is narrower than the code.
  `pattern/PATTERN-test-speed.md` says "the gate's own machine", which matches it.
- A change that edits only a package's `testdata` should name that package under `tests changed:`
  (`touchedDirs` in `internal/gatecli/budget.go`).
  No test covers this.
- A loaded CPU rise beside a count rise the re-run cleared should print both notices
  (`checkCosts` in `internal/gatecli/ratchet.go`).
  No test covers this.

Closes #492
Closes #493

## Merge danger

**Door:** two-way
**Blast radius:** gate
