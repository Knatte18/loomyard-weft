# Let Describe read the earlier description it replaces

The Describe prompt limited its sources and did not list the archived earlier change description.
An agent that needed facts the diff cannot show, such as a failure's cause or how often it occurred,
had to stop and ask whether it may read that file.

The new fragment `contracts/stencils/landing/landing-fragment-earlier-facts.md` adds two sources,
and both the Describe prompt and the Describe review prompt include it:

- the latest `summary-<UTC time>.md` beside the description, when the run has one;
- the board notes the run filed.

Both are sources only of facts the diff cannot show.
The writer checks each such fact against the current diff before relying on it, and never copies the text itself.
A count of how often something occurred may come from these sources.
Every other figure, sizes and test results included, comes from the current tree and the run records.
The reviewer accepts either source for a fact the diff cannot show, unless the diff contradicts it.

To check by hand:

- In `landing-fragment-earlier-facts.md`, confirm that the rule does not both allow and forbid a count
  taken from the earlier description or a note: it allows a count of how often something occurred,
  and sends every other figure to the current tree and the run records.

## Merge danger

**Door:** two-way
**Blast radius:** stencils
