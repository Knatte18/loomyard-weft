---
verdict: CONTINUE
rationale: "Round 1 carries a BLOCKING finding, F1 (cards 5, 6 and 8 keep the step order of three moved verbs in the engine, against D3, with no Added after Discussion entry); F12 relabelled LOW to BLOCKING because it cites PATTERN-test-speed; both focus departures ratified."
---

The loop has not converged.
F1 alone requires `CONTINUE`: it is BLOCKING and stays BLOCKING.

## Relabels

- F12 goes from LOW to BLOCKING, class `design` unchanged.
  Its review entry cites `PATTERN-test-speed`'s one tier per file, and the constraints bar a judge from holding a finding that cites a listed entry below BLOCKING.
  The entry words the breach as a risk ("may land beside them"); the verdict is `CONTINUE` with or without this relabel.
- F2 stays MEDIUM.
  It cites a stale line in the `PATTERN-run-fsm` background that D7 requires moving, not a card breaking the entry's rule, and the review's `## Rejected` section says the same.

## Focus departures

- Ratified: the reviewer did not trace the whole bodies of `pushOwedCodeTip` and `parentAheadByOwnMergeOnly`, so card 6's owed-tip order is only partly verified.
  The gap is stated openly and goes into the round 2 focus.
- Ratified: the reviewer walked the merge flows of cards 10 and 11 and found every branch expressible, but did not read `MergeBlocked` or `readForeignProbes`.
  Both go into the round 2 focus.
