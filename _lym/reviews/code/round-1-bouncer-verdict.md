---
verdict: CONTINUE
rationale: "F2 cites a breach of PATTERN-one-job-text (a pointer at contracts/orchrole/orch-role.md:393 naming no fragment, verb or spec), so it is gating under the constraints: relabelled from LOW consistency to BLOCKING design; F1, F3, F4 and F5 are non-gating LOW or NIT."
---

## Departure from the review's labels

**F2** is relabelled from LOW `consistency` to BLOCKING `design`.
Its own entry says the line breaks `PATTERN-one-job-text`, which requires a pointer to name the fragment, the verb or the spec.
The constraints make a finding that cites a rule breach gating, and the rubric's `design` class covers a change that breaks the repository's invariants.
Where this conflicts with the class-only reading of the decision rule, and with the round facts' gating count of 0, the constraint on rule entries wins.

The fix itself is a one-line pointer correction that the finding text already states.

## Other findings

F1, F3, F4 and F5 keep the review's labels.
None of them reports a breach of a listed entry: F3 reports that a rule document's own wording no longer covers the new specs, and F1 cites the goal, not an entry.

The review carries no `## Focus departures` section, so there is none to ratify.
