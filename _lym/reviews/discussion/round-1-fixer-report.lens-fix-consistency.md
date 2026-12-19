```yaml
lens: fix-consistency
outcome: reported
```

Task: check the fix's changes to the decision record against the sibling decisions, criteria and notes they touch (fix-consistency lens).

**[MEDIUM] D7's "before any card runs" disagrees with the changed Notes bullet.**
- Changed text: D7 now reads "Right after that call the run copies each package's before row … into the change description's figures, before any card runs". The second Notes bullet now reads "and the card that makes it records the before rows as D7 says."
- Problem: the Notes bullet has a card make the before call. A card that runs the call and records its rows cannot do so "before any card runs".
- Evidence: Notes, "D7's before costs need a whole-package `tier1` gate call before the first card that changes the six packages, and the card that makes it records the before rows". D7 means before any card that changes the six packages, or before any later card. The two texts need to say the same thing.

**[LOW] D6's zero-after clause left the Review: D7 criterion stale.**
- Changed text: D6 now says "a package that holds no `tier1` test after the cut states 0 `tier1` git calls and processes after, with that reason, in place of a row."
- Problem: the Review: D7 criterion was not updated. It still asks for "each cost with the measured time of the row it comes from, as D7 says". A 0 figure stated in place of a row has no row and no measured time.
- A second gap in the same criterion: D7's new fallback states a row's "measured time and host", but the criterion asks for the measured time only.

**[LOW] The D2 Bound's extension left its own "so" clause and its criterion twin as they were.**
- Changed text: "Bound: a moved function makes no gate, verify-tree, git or file call and carries no duration literal or `MS`/`Ms` constant out of a file that `cmd/lym/daemonwakeups_test.go`'s wait-file list names, so no guard that watches its source file by name loses sight of a call it scans for."
- Problem 1: the closing clause still says "a call it scans for", but the wake guard scans for literals and constants, not calls.
- Problem 2: the Review: D2 criterion still reads only "the rule sits in a new file and makes no gate, verify-tree, git or file call". The new literal bound has no check in the criterion.

**[LOW] D2's new ordered stages read against "one pure function … one `tier0` table test".**
- Changed text: "the decision is split into ordered stages, each a pure function over the facts read before it".
- Problem: the unchanged D2 opening says a decision "moves into an unexported pure function … with one `tier0` table test". The D2 criterion says "each rule moved into a pure function has one `tier0` table test". Neither text says whether a staged rule has one table over all its stages or one table per stage.

**[LOW] The fallback sentence's "no such row" lost its antecedent.**
- Changed text: "A package whose before call left no such row states the newest `tier1` row of `lym gate report` without `--slug` …"
- Problem: the new "Pinned in …" sentence now sits between this fallback and the measured-time rule that "such row" refers to.

I made no further tool calls and created no throwaway repository.
