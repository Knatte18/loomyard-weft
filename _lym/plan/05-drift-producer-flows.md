# Card 5 — drift-producer-flows

**Edit:**
- `internal/driftengine#TestDriftBaseline`
- `internal/driftengine#TestDriftAwait`
- `internal/driftengine#TestDriftExpect`
- `internal/driftengine#TestJudgementGate`

**Uses:**
- `internal/driftengine#newBaselineFixture`
- `internal/driftengine#newExpectFixture`
- `internal/driftengine#newCommitStore`

**After:**
- `2-drift-rig`

**Intent:**
Make each drift producer's existing test its flow over the rig card 2 placed (D4), so no producer gains a top-level test.

- `TestDriftBaseline` drives the baseline producer through its verb: a first baseline sealed and committed, a baseline over an existing capture, and the refusal while the capture lock is held, asserting the `Result` and the records commit.
- `TestDriftAwait` drives the await producer: an arrived capture, one that times out, and a resumed wait, asserting the `Result` and its way forward.
- `TestDriftExpect` drives the expect producer from seeded records through the agent's arrival to its expectation, asserting the `Result`, the expectation file and the records commit.
- `TestJudgementGate` drives the judge producer's gate over a judgement file: a pass, a missing entry and a malformed one.
- Each flow is a table whose rows are the test's current cases, kept as they assert today; a case another of its rows already reaches through the same branch with the same assertion merges into that row.
  The flows assert what the package exports or records, never an unexported field (D4).
  A held-lock row asserts drift's own wait or refusal, never the lock's semantics.

The narrow tests of the same producers, such as `TestSealAndBaseline`, `TestCheckMainCapture` and `TestSeatTables`, stay for card 7 to judge against these flows.
The four flows keep their cases, so their run time stays about the two seconds they take today in one `tier0` run.

**ImpactSummary:** Test-only inside `internal/driftengine`: four existing tests become tables over the rig, names kept; no helper signature, production file or other package changes.
