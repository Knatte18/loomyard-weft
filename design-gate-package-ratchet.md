# Hold each test package to its own speed per machine, so gates cannot grow slow again

`gate-package-ratchet` · Task · enhancement, gate, testkit · running · Code-Burler-Review

The gates grow slow again weeks after each cut, since nothing holds a package to the cost it reached.
`internal/fabricengine` went from about 2.5 min to under 20 s after the restructuring, and now runs over 60 s in a whole-tree finalize call on Neve;
its `gate.package_budget_exempt` entry of 345 s let it grow back unnoticed.

Seconds are an unreliable measure of a test package's cost.
They depend on the machine: Septim runs about three times as fast as Neve, so a test that takes 180 s on Neve passes a 60 s budget on Septim.
They also depend on the machine's load: Neve runs agents beside its gates and swaps under load.

Operator decision (2026-12-17): build a ratchet on measures that do not depend on the machine or its load, with seconds only as an upper bound.

## What to measure per package and tier

- Counts of the costly operations its tests make: processes started, git calls, tmux servers started,
  and the total time its tests spend in sleeps and waits on a deadline or poll.
  These do not depend on the machine or its load, and a rise names why a package got slower.
  The counting lives in `internal/testkit`, beside `tmuxkit` and the git helpers, so every test counts through it.
- The CPU time, user and system, of the package's test binary and the processes it starts.
  It depends on the machine but little on its load, so its baseline is kept per machine.
- The wall time stays recorded, as today.

## The ratchet

- lym keeps a baseline of each package's counts, and of its CPU time per machine, from the tier run records.
  A baseline follows the package down when it costs less, and never rises by itself.
- A gate call fails when a package the change touches rises over its baseline:
  any count above it by more than a set margin, or its CPU time on the same machine by more than a set factor, 1.5 by default.
  A package the change does not touch, over its baseline, gets a notice.
- A package with no baseline yet is judged by `package_budget_sec` alone.
- `package_budget_sec` stays as an upper bound in wall seconds on every machine, for a test that hangs.
  `package_budget_exempt` goes away once the ratchet holds every package.
- A change that must make a package costlier, such as a new broad test, raises its baseline only through a stated step the run records, never silently.
- `lym gate report` shows each package's baseline and its latest counts and CPU time.

## Tests

Extend the existing budget tests in `internal/gateslot` and `internal/gatecli` with a package whose counts rise over its baseline,
and one whose CPU time rises on one machine and not on another.
