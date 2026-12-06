# Tune the raddle stencil from the splits raddle has made

`raddle-stencil-tune` · Task · research, loom, stencil · running · Code-Burler-Review

## Seen (operator, 2026-12-05)

Raddle is not good enough today to run alone after a motif.
Most of the work is tuning Raddle-Write's stencil, `contracts/stencils/raddle/raddle-template-agent.md`:
an extra review seat adds nothing without a good stencil to start from.

## Decision (operator, 2026-12-05 and 2026-12-06)

- Read every raddle split the hub's history holds: the decision records under the Bolt checkout's `raddle/` directory,
  the parts each filed, and how each part went after filing,
  such as parts merged, split again, cancelled or landing far from their stated size.
- Classify each split's faults and tie each fault to the stencil passage that led the writer wrong.
  Commit the classification as a report under `docs/research/`, with a table of every split read and its faults.
- Change the stencil only where at least two splits show the same fault,
  and name in the change description each change with the splits that show it.
- Check the tuned stencil on exactly two past decision records whose outcome is known:
  one Raddle-Write call each with the tuned stencil, no repeats, and compare its split with the original split and its outcome in the report.
- The report also sorts every fault found by what would stop it:
  the stencil, a mechanical check after Raddle-Write (such as two parallel parts changing the same package, or a missing dependency),
  or a second agent seat that reviews the split with the decision record and the code.
  For the faults only a second seat would stop, it states what that seat must check and the splits that show each.
- Building the second seat is no part of this task; its own task is filed from the report.
