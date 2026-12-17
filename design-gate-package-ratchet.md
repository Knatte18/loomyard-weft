# Hold each test package to its own speed per machine, so gates cannot grow slow again

`gate-package-ratchet` · Task · enhancement, gate · starting · Worktree-Create

The gates grow slow again weeks after each cut, since nothing holds a package to the speed it reached.
`internal/fabricengine` went from about 2.5 min to under 20 s after the restructuring, and now runs over 60 s in a whole-tree finalize call on Neve;
its `gate.package_budget_exempt` entry of 345 s let it grow back unnoticed.
A fixed budget in seconds also means different things per machine: Septim runs about three times as fast as Neve,
so a test that takes 180 s on Neve passes a 60 s budget on Septim, where most gate calls run.

Operator decision (2026-12-17): build a per-machine ratchet in place of another study.

## What to build

- lym keeps a baseline of each Go test package's time per tier on each machine, from the tier run records.
  A machine's baseline follows the package down when it runs faster, and never rises by itself.
- A gate call fails when a package the change touches runs more than a set factor over its own baseline on the same machine, 1.5 by default.
  The check re-runs such a package once alone with the test cache off before it fails the call, as the budget check does today.
  A package the change does not touch, over its factor, gets a notice, as today.
- A package with no baseline on the machine, or a machine with too few records for one, is judged by the fixed budget alone.
- `package_budget_sec` stays as an upper bound on every machine.
  `package_budget_exempt` goes away once the ratchet holds every package.
- A change that must make a package slower, such as a new broad test, raises the baseline only through a stated step the run records, never silently.
- `lym gate report` shows each package's baseline per machine and its latest time.

## Tests

Extend the existing budget tests in `internal/gateslot` and `internal/gatecli` with a package over its baseline on one machine and within it on another.
