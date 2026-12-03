# Settable waits in the farm subprocesses for gatecli tests

`gatecli-farm-flow-waits` · Note · enhancement, gate, farm

## Seen (2026-12-03, broad-tests-gatecli's timing and the board tidy after its landing)

`broad-tests-gatecli` (`65dc89da1`) cut the gatecli tests, but its timed runs showed no gain:
median 71.9 s before and 81.5 s after, the after runs at load 29 to 51.
The slowest tests are farm flows that wait out durations inside the farm listener and server subprocesses,
and no test seam reaches those durations.

## Idea

Make the farm listener's and server's waits settable from a test, through a flag or environment value the subprocess reads,
so the gatecli farm flows run with short waits, then lower or drop gatecli's `package_budget_exempt` row.
