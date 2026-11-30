# darn-asks-parent-for-test-run: BLOCKING findings deferred at Code-Bouncer round 1

`darn-asks-parent-deferred-428132` · Task · bug · running · Code-Burler-Review

## Status after the landing (`41c7557e0`)

F2's change is on main: the constants `gatedReportedFailureRun` and `gatedReportedFailureAsk` and their assertions are gone, so nothing named below is left to delete.
The landed change description says no test covers the new wording.
Not done: no `No test seam` entry was recorded for the run.
Still to judge: the `gatedNoGateStep` match in `internal/darnengine/spec_test.go` and `internal/loomcli/wiring_darn_test.go`, which the landing only shortened.
The landing's "To check by hand" asks whether that remaining match is acceptable.

## As filed

Run darn-asks-parent-for-test-run accepted round 1 at Code-Bouncer past its spent review budget with BLOCKING findings open.
The round's fixer deferred them, and the task's scope was closed, so they are filed here for a new task.

Open BLOCKING ledger entries: spec-test-pins-gated-fragment-prose.

Deferred findings:

- F2: The new constants gatedReportedFailureRun and gatedReportedFailureAsk, and their uses in TestDarnSpec's gate-fixed row, pin the gated fragment's static prose, which PATTERN-test-speed's test economy forbids; gatedNoGateStep already shows Go chose the gated fragment. Deferred because: The two assertions and their constants are deleted and the change description says No test seam, but the parent's No test seam entry is not recorded and was not asked for: this session may message the parent only to flag a ruling.
