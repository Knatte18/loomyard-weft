# Reflection report — status-line-row-kind

## Notes read

- `loom-halt.md`: Finalize halted `blocked` with the fixer attempts spent.

## Filed

- https://github.com/Knatte18/loomyard/issues/369:
  `TestDobby_ReexecsOntoAReplacedBinary` leaves a board pusher running and fails `internal/beamcli`.
- https://github.com/Knatte18/loomyard/issues/370:
  the landing gate does not rerun a leaked-process package failure.
- https://github.com/Knatte18/loomyard/issues/371:
  the spent-attempts halt reports an empty fixer commit range and does not say the attempts went to an earlier failure.

## Not filed

- The earlier landing-gate failures of the same Finalize step (a build break and two tests after the parent merges)
  were about the task's own code.
- The long gap inside the fixer session was a machine hibernation.
- Seen in the Finalize trace but not behind the halt, so not filed:
  in `verify-8.log`, the subtest `TestRunFarmFallsBackAndRerunsLocally/a_resource_shortage,_and_a_second_one_locally`
  failed once and passed on the rerun.
  Its failure output carries "resource temporarily unavailable",
  after which the outer gate reran the whole tier as a resource shortage.
