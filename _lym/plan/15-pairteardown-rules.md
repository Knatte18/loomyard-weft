# Card 15 — pairteardown-rules

**Create:**
- `internal/pairteardown/rules.go`
- `internal/pairteardown/rules_test.go`
- `plan:internal/pairteardown#skipFacts` -> `type skipFacts struct`
- `plan:internal/pairteardown#skipDriverChecks` -> `func skipDriverChecks(f skipFacts) bool`
- `plan:internal/pairteardown#sessionDownFacts` -> `type sessionDownFacts struct`
- `plan:internal/pairteardown#sessionDownSettled` -> `func sessionDownSettled(f sessionDownFacts) bool`
- `plan:internal/pairteardown#quietWaitFacts` -> `type quietWaitFacts struct`
- `plan:internal/pairteardown#quietWaitStep` -> `type quietWaitStep int`
- `plan:internal/pairteardown#nextQuietWaitStep` -> `func nextQuietWaitStep(f quietWaitFacts) quietWaitStep`
- `plan:internal/pairteardown#ownedEndFacts` -> `type ownedEndFacts struct`
- `plan:internal/pairteardown#ownedEndStep` -> `type ownedEndStep int`
- `plan:internal/pairteardown#ownedEndAnswer` -> `func ownedEndAnswer(f ownedEndFacts) ownedEndStep`
- `plan:internal/pairteardown#removeFacts` -> `type removeFacts struct`
- `plan:internal/pairteardown#removeStep` -> `type removeStep int`
- `plan:internal/pairteardown#removeSteps` -> `func removeSteps(f removeFacts) []removeStep`
- `plan:internal/pairteardown#claimFacts` -> `type claimFacts struct`
- `plan:internal/pairteardown#chooseClaimWrite` -> `func chooseClaimWrite(f claimFacts) claimOutcome`
- `plan:internal/pairteardown#claimOutcome` -> `type claimOutcome int`
- `plan:internal/pairteardown#endedFacts` -> `type endedFacts struct`
- `plan:internal/pairteardown#endedRequest` -> `func endedRequest(f endedFacts) endedAnswer`
- `plan:internal/pairteardown#endedAnswer` -> `type endedAnswer struct`
- `plan:internal/pairteardown#battenFacts` -> `type battenFacts struct`
- `plan:internal/pairteardown#battenAliveFrom` -> `func battenAliveFrom(f battenFacts) bool`
- `plan:internal/pairteardown#probeFacts` -> `type probeFacts struct`
- `plan:internal/pairteardown#quietFrom` -> `func quietFrom(f probeFacts) (bool, string)`
- `plan:internal/pairteardown#cancelFacts` -> `type cancelFacts struct`
- `plan:internal/pairteardown#cancelStep` -> `type cancelStep int`
- `plan:internal/pairteardown#nextCancelStep` -> `func nextCancelStep(f cancelFacts) cancelStep`
- `plan:internal/pairteardown#runReadFacts` -> `type runReadFacts struct`
- `plan:internal/pairteardown#runReadStep` -> `type runReadStep int`
- `plan:internal/pairteardown#nextRunReadStep` -> `func nextRunReadStep(f runReadFacts) runReadStep`
- `plan:internal/pairteardown#TestTeardownRules` -> `func TestTeardownRules(t *testing.T)`

**Edit:**
- `internal/pairteardown#Teardown.driverChecksSkipped`
- `internal/pairteardown#Teardown.settledForSessionDown`
- `internal/pairteardown#Teardown.judgeRunLockHolder`
- `internal/pairteardown#Teardown.waitQuiet`
- `internal/pairteardown#Teardown.EndSession`
- `internal/pairteardown#Teardown.endOwnedBeforeSession`
- `internal/pairteardown#Teardown.endOwnedUnderWriteLocks`
- `internal/pairteardown#Teardown.holdRecordsWriteLocks`
- `internal/pairteardown#Teardown.RemovePair`
- `internal/pairteardown#Teardown.clearStray`
- `internal/pairteardown#Teardown.clearWorktreeSandbox`
- `internal/pairteardown#Teardown.settleBoardClaim`
- `internal/pairteardown#Teardown.removalOf`
- `internal/pairteardown#Teardown.teardownEnded`
- `internal/pairteardown#Teardown.OriginSeams`
- `internal/pairteardown#Teardown.registeredBattenAlive`
- `internal/pairteardown#Teardown.probeQuiet`
- `internal/pairteardown#Teardown.EndForCancel`
- `internal/pairteardown#runReader.read`

**Uses:**
- `internal/pairteardown/doc.go`

**Extends:**
- `docs/benchmarks/test-cut-landing-fabric.md`

**Intent:**
Move the order and choices of `Teardown` over what it read (D3) into pure functions in `internal/pairteardown` with tier0 rows, the package having too few rules for a core of its own.
The pure functions it already has stay with their tests: `settleClaim`, `allAtQuestion`, `runLockHolderPasses`, `runLockRefusal`, `liveStrandGUIDs`, `machineNamesOf`, `subjectRuns`, `sessionsOfOtherPairs`, `logArchive` and `closeOpenPullRequest`.

- Skip: `skipDriverChecks` holds `driverChecksSkipped` (verdict ended or owned elsewhere, paused cover, claim done, landed with no live batten, quiet at a question);
  `sessionDownSettled` holds `settledForSessionDown`; `judgeRunLockHolder`'s stopped rule is a row of it.
- Busy and quiet: `nextQuietWaitStep` holds `waitQuiet`'s retry count, quiet and the refuse-or-pass choice and `EndSession`'s skip-or-wait order;
  `quietFrom` holds `probeQuiet`'s rule (every lock free, loop free, driver lock free and no live, non-retiring driver strand);
  `ownedEndAnswer` holds `endOwnedBeforeSession`'s and `endOwnedUnderWriteLocks`' survivor and driver-lock choices and `holdRecordsWriteLocks`' rule (the pair lock only while its records worktree exists; not held is busy).
- Cancel: `nextCancelStep` holds `EndForCancel`'s busy retry-once, its gating of the strand stop, PR close and loop seize on a standing worktree, and the loop lock release.
- Claim: `chooseClaimWrite` holds `settleBoardClaim`'s reads-when and outcome-to-status mapping (done, draft, or nothing plus its warning).
- Removal and sandbox clear: `removeSteps` holds `RemovePair`'s landed rule, the sandbox clear's failure and its way forward, `clearStray`'s fall-through errors,
  the clear's own skip when no harden sandbox directory stands, and the order run mail, ledger entry, account row, claim; `removalOf`'s review-pair request is a row.
- Origin seams: `endedRequest` holds `teardownEnded`'s request (local, refuse when busy, ended; a wake hold or earlier snapshot forces and snapshots) and its report mapping (driver busy and pair busy to their busy kinds),
  and `OriginSeams`' live-pair rule (paused is not live, else not quiet).
- `battenAliveFrom` holds `registeredBattenAlive`; `nextRunReadStep` holds `runReader.read`'s choices, so `TestReadRun`'s rules have rows.

Each `Teardown` method keeps its signature and every read and effect in its order, and asks the function at each choice; each refusal and way forward keeps its words.
`TestTeardownRules` in `internal/pairteardown/rules_test.go` (tier0, package `pairteardown`) is one table of `{name, got, want}` rows over these functions, with literal expected values,
since the rules are many small ones of one package; a row asserts the step, kind or flag, not whole text.
It raises the package's count by one before the cut card: run `lym gate baseline raise github.com/Knatte18/loomyard/internal/pairteardown --reason <why>` naming it, and add the line to the figures file (D8).
`internal/pairteardown/teardown_enforcement_test.go` stays (D7).
The table adds under 0.1 seconds to one tier0 run.

**ImpactSummary:** Teardown's methods inside pairteardown ask new pure functions at each choice with unchanged signatures and words; `New` and every caller across the CLIs stay as they are.

**Commit:** 15: Move Teardown's choices into pure functions with table rows
