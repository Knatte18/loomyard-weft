---
verdict: CONTINUE
rationale: "F1 cites a violation of PATTERN-config-layers (a changed meaning of claude.pacing.weights with no reinterpretation or flag), so it is gating and relabelled from MEDIUM to BLOCKING"
---

F1 is the one departure: its effective severity is BLOCKING, and its class stays `decision`.
The review entry shows it cites a listed PATTERN entry, and the constraints make such a finding gating at BLOCKING.
This conflicts with the decision rule's reading that only a `design` finding is gating, which the round facts follow with a gating count of 0; the constraint wins.

Whether the entry reaches a `CategoryMachine` key is still open.
The reviewer leaves it to the run's parent, and the judge does not settle it.
F1's fix text defers that choice to the parent, and F2's wording depends on it.

The other findings alone would not hold the loop open: F3 is `design` at LOW, and F2, F4 and F5 are non-gating.

The review has no `## Focus departures` section, so there is none to ratify.
