# Card 4 — drift-verify-table

**Edit:**
- `internal/driftengine#TestDriftVerify`

**Delete:**
- `internal/driftengine#TestDriftVerify_ParentAgreementCarriedWhileAsking`
- `internal/driftengine#TestDriftVerify_RunAgentCapsTheParentAskByTheRunsStart`

**Uses:**
- `internal/driftengine#newVerifyFixture`
- `internal/driftengine#verifyFixture`

**After:**
- `2-drift-rig`

**Intent:**
Make `TestDriftVerify` a table whose rows are the verify cases its subtests hold, each near-twin group merged into one row (D4), over the `verifyFixture` the rig card 2 placed.

- A row names its seeded state (cells, stored rulings, command, open session, ask, loosened range), the judge's scripted answer, and the expected outcome: the pass's Done or Stuck, its way forward's prefix, the records the store commits and the judge spawns the fixture counts.
- The near-twin groups that merge, each into one row with the differing input as a field:
  the dropped-checks pair and the three "under command" variants of the loosened range;
  the three gone-snapshot cases of an open session;
  the four "change before or after the session" cases of a hand edit;
  the unanswered-ask cases with and without a diff command;
  and the seed-rulings, run, Done-or-Stuck cases (no stored ruling, stored ruling, does-not-match, open range with its why).
  Every other subtest becomes one row, its assertions kept.
- `TestDriftVerify_ParentAgreementCarriedWhileAsking` and `TestDriftVerify_RunAgentCapsTheParentAskByTheRunsStart` (`judgeparent_test.go`) drive the same verify pass, so each becomes a row of the table and is deleted.
  `TestParentAgreementGate`, `TestJudgeAskLimit`, `TestJudgeAskLine` and `TestJudgementSummary` test other functions and stay for card 6 to judge.
- A row asserts outcomes the package exports or records (D4): the `Result` the verb returns and the records the commit store holds, never an unexported field.

The table holds the cases its subtests and the two folded tests hold, so its run time stays about the four seconds those take today in one `tier0` run.

**ImpactSummary:** Test-only inside `internal/driftengine`: one test is restructured into a table and two of its twins are deleted; no helper, production file or other package changes.
