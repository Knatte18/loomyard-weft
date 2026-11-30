Forking implementers for the fabric core add and clone plan

Card 8 conflicts with the overview's decision that every engine branch a core rule feeds keeps a test.
The batch 08 implementer reported that, following the card, it removed five `TestAdd_AdoptOnly` subtests,
and that no hub test now pins the mapping to `*ErrRecordsWorktreeNotPair` or the task-branch case of `*ErrNotLive`.
It also reported that its two literal mutation lists were taken from the new code's output,
not from a run against the old code as the card asked, with the order checked by reading the old `Add` and `rollbackAdd`.
Review of card 8 should look at both.
