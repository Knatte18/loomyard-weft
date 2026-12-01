# Gate run record shows a memory guard kill

`gate-record-guard-kill` · Task · enhancement, gate · draft

Depends on: [`gate-filter-report-fixes`](design-gate-filter-report-fixes.md), [`cold-fixer-changes-behaviour`](design-cold-fixer-changes-behaviour.md)

## Seen (2026-12-01)

The Finalize time study (`docs/research/speed/finalize-time-2026-12-01/report.md`) counted 102 `memory guard killed` lines in the gate logs of 11-29 to 12-01.
All came from the memory guard's own tests, so a count of log lines does not tell whether a real gate run was killed.
The gate run record has no field for a kill.

## Idea

Record in each gate run record whether the memory guard killed the run, and which process it killed, so a study or report reads real kills from the record.
