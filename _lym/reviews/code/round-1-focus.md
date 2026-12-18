---
round: 1
focus:
  - "internal/dobbyengine/knockoff.go coverStall: the wait check now applies to every covered kind, not only questions. Settle whether a stalled stall under a wait still stands as the covering one, and whether the cover begin/end bookkeeping (CoveredAt) and the chase-interval restart stay right when a wait starts or expires."
  - "internal/dobbyengine/knockoff_test.go TestKnockOffs_ChaseWait: the single test became a table with two cases. Settle whether each case still proves that a later stall at the waited stall's place is chased, with the same chase-count strictness as before, and whether the tick durations really reach the later stall's chase."
  - "Prose in doc.go, the knockoff.go header and the coverStall comment, plus the template.yaml halt_chase_min text: settle whether each says what the code does, including the new claim about a run held by a pause lym set on its own, and whether the comment conventions hold."
  - "Scope against the Goal's nine concerns: the diff touches only the knock-off wait, the halt-chase text and one test. Settle which listed concerns the diff addresses, and whether the record or commit messages say what became of the others."
---

The decision record holds only a Goal and Idea; its Scope, Decisions and Acceptance sections are empty, so the Goal's concern list is the answer key.
