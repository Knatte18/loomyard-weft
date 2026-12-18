# Keep line breaks in halt reports and cut log tails between lines

A halted run could report its reason as one run-on line, with the log tail starting mid-path
and the failure that mattered buried among passing-test output.
This change keeps the line structure in the halt report and puts the failure lines first.

Closes #505

## What changes

- A bounce budget halt whose cause is an earlier stuck step now sets `HaltReport`:
  the halt and its way forward, then that step's name and its reason with line breaks kept.
- A reroute-cap halt whose producer gave a reason now sets `HaltReport` the same way.
- A failed verify result whose log names no failing test or package now lists its failure lines ahead of the log tail:
  the budget findings and the closing line of failed runs.
  Budget findings are left out of that list when the run stops on them alone, since the opening sentence names them.
- That log tail now starts at a line boundary.
  When only blank space follows the line the cut lands in, that line is still quoted from mid-line,
  so an overlong last line is not lost.

## Design notes

- `Reason` in the result and the status file's error text stay on one line; `HaltReport` is the multi-line form.
- A history entry for a stuck step routed onward now stores the producer's trimmed reason with its line breaks,
  so a later budget halt can quote it whole.
  A revert does not rewrite the multi-line reasons already stored, so the merge door below is one-way.

## To check by hand

- No halt note from a live bounce budget halt, reroute-cap halt or failed verify result has been inspected.

## Merge danger

**Door:** one-way
**Blast radius:** shedengine
