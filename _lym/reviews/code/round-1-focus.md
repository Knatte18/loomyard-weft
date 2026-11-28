---
round: 1
focus:
  - "internal/kwinplace/places.go, updatePlaces: the gone home is now cleared before and independently of the Landed, Fallback and Overflowed conditions. Settle, for every combination of those with HomeGone, what home and order key the entry ends with, which combinations the planner and report can produce, and whether each outcome meets the amended board entry."
  - "How HomeGone and Fallback are derived and how Home and OrderKey are read, across the planner, the report and every way a placement ends (Settle included): is there a path where a removed desktop stays recorded as a home, and is the change description's claim that clearing it leaves placement unchanged borne out?"
  - "The new sentences in internal/kwinplace/doc.go and the updatePlaces doc comment: do their conditions for forgetting and for taking a new home match what the code does in every case?"
  - "internal/kwinplace/places_test.go, TestUpdatePlaces: does the new row pin both the cleared home and order key as the name states, and is any behaviour the reordered condition affects left uncovered or already covered by another row?"
  - "The commit's Root-Cause trailer and _lym/landing/summary.md: does the code at the review base and in the diff bear out each claim, including that the new test fails without the fix and the Merge danger door and blast radius?"
---

Seeded from the decision record, whose only settled content is the board entry under `## Goal`: verify the gone-home case, and when it holds, either record the desktop used as the new home or state why the old home is kept.
The range is one code commit touching `internal/kwinplace`.
