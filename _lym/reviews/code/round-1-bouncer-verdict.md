---
verdict: CONTINUE
rationale: "F1, relabelled from scope to design, is a MEDIUM gating finding: triage note waits do not judge a started run by its paths, against the record's Design"
---

One finding is relabelled: F1, from class `scope` to `design`, severity unchanged at MEDIUM.

F1's own entry shows the mislabel.
It reports that the record's Design judges a started run by its branch and plan paths, and that `triageNotes` compares `other.Touches` alone.
This is not an overlooked site: the doc comment and the change description state the omission as a design decision, for a reason the review says does not hold.
That is an implementation that does not make the change the answer key asks for, which is the `design` class.
The fix also moves a reader into a shared package, and the review leaves the import-cycle question unverified, so that new code needs a fresh review.

No other finding is relabelled.
The facts count no gating finding because they use F1's original class.
F7 is the only finding filed as `design`, and it is LOW.
No finding is BLOCKING, and none cites a PATTERN entry.
The review has no `## Focus departures` section, and there is no earlier ledger.
