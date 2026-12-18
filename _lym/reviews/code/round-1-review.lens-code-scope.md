```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope. I traced each change in the diff to the board entry's goal points, and checked that each goal point is built.

**Decisions.** The record is a decision record alone. Its `## Goal` Idea has two points, and it has no `Added after Discussion` entries.
- **G1:** once a landing gate passed on a head, Finalize runs no other whole gate on that head while it holds the parent lock (`_lym/discussion/decision-record.md:19`).
- **G2:** a rerun of failed tests that passes settles those tests, and the gate goes on from there rather than starting over (`_lym/discussion/decision-record.md:20`).

**Per change:**
- **C1, the new probe-pass branch** (`internal/landingshed/finalize_batch.go:679-682`): a probe that passes or skips stands for the prefix's gate as a pass, and no whole gate runs. It traces to G2. It also traces to G1 in the Seen case: the bisection's prefixes ran a whole gate under the same parent lock after the probe passed, which matches the Seen timeline (probe, whole gate passes, probe alone, third whole gate).
- **C2, comment updates:** the `gateChainCommit` and `bisectBatch` docs (`finalize_batch.go:506-509`, `598-604`), `doc.go:110-111` and the `failedTestsProbe` doc (`verifygate.go:437-439`). C1 forces these, because the old text said a passing prefix runs the whole gate.
- **C3, test table** (`internal/landingshed/finalize_batch_test.go:249`, with `ProbePassesWholeFails` removed): C1 forces this, because it changes the behaviour the `ProbePasses` row pins.

**Per decision:**
- **G1:** C1, in the Seen case. Gating the same commit's tree again was already covered before the diff. Batch and landing gates share one set of `verifytree` paths (`verifygate.go:177-193`), so a tree that already passed comes back `StatusSkipped`. A chain with no probe still gates each prefix whole, but each prefix is a different commit, so I don't count that as a G1 gap.
- **G2:** C1. The solo and leader-chain paths already met it: `rerunTestFailure` returns the passing rerun, so the gate does not run whole again (`verifygate.go:399-403`).

Findings: none under this lens. Every change traces to G1 or G2 or is forced by C1, and both decisions are built.

Tool calls:
- Read `internal/landingshed/verifygate.go:160-199` (`newLandingGate`, `newBatchGate`, `newVerifyGate`), to check whether the batch and landing gates share verify records, which decides whether gating a tree that already passed runs again. My context lacked these definitions.

I created no throwaway repository.
