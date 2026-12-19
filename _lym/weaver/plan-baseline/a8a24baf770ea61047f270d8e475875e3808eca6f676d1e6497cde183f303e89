# Card 32 — shedadapters-rig

**Create:**
- `internal/shedadapters/roundfiles_test.go`

**Move:**
- `internal/shedadapters#bouncerLedgerContent`
- `internal/shedadapters#openGatingLedgerContent`
- `internal/shedadapters#taggedLedgerContent`
- `internal/shedadapters#taggedEntry`
- `internal/shedadapters#evidenceLedgerContent`
- `internal/shedadapters#writeEvidenceLedger`
- `internal/shedadapters#evidenceEntry`
- `internal/shedadapters#writeFactsLedger`
- `internal/shedadapters#writeFactsReview`
- `internal/shedadapters#factsFinding`
- `internal/shedadapters#factsLedger`
- `internal/shedadapters#factsFindings`
- `internal/shedadapters#writeFactsRound`
- `internal/shedadapters#writeFactsFile`
- `internal/shedadapters#decisionReviewContent`
- `internal/shedadapters#reviewFixtureFinding`
- `internal/shedadapters#carriedReviewContent`
- `internal/shedadapters#openFindingLedger`
- `internal/shedadapters#writeVerdictAndLedger`
- `internal/shedadapters#layoutCirclingRun`
- `internal/shedadapters#writeRoundFile`
- `internal/shedadapters#writeRoundPair`
- `internal/shedadapters#writeJudgedRound`
- `internal/shedadapters#writeRoundFileWith`
- `internal/shedadapters#writeAcceptedRound`
- `internal/shedadapters#writeReport`
- `internal/shedadapters#writeCompleteRound`
- `internal/shedadapters#writeEscalationRecord`
- `internal/shedadapters#recordCirclingDecisionOverEscalation`
- `internal/shedadapters#recordDecision`
- `internal/shedadapters#requireArchived`
- `internal/shedadapters#archivedSiblings`
- `internal/shedadapters#archivedSiblingPath`
- `internal/shedadapters#archivedRunDirPath`
- `internal/shedadapters#assertNoArchivedRunDirSibling`
- `internal/shedadapters#stampedSiblingCount`
- `internal/shedadapters#decisionBouncer`
- `internal/shedadapters#judgedDecisionBouncer`
- `internal/shedadapters#decisionBouncerFor`
- `internal/shedadapters#escalationBouncer`
- `internal/shedadapters#circlingBouncer`
- `internal/shedadapters#layoutCirclingBouncer`
- `internal/shedadapters#circlingSeams`
- `internal/shedadapters#newReentry`
- `internal/shedadapters#reentry`
- `internal/shedadapters#reentryOption`
- `internal/shedadapters#newAmendment`
- `internal/shedadapters#amendmentRow`
- `internal/shedadapters#newStalemateHarness`
- `internal/shedadapters#stalemateHarness`
- `internal/shedadapters#layOutStalemateRound`
- `internal/shedadapters#layoutBouncerRun`
- `internal/shedadapters#bouncerJudgeFixture`
- `internal/shedadapters#layoutApprovedGeneration`
- `internal/shedadapters#judgeFakeShuttle`
- `internal/shedadapters#sequencedJudge`
- `internal/shedadapters#verdictShuttle`
- `internal/shedadapters#convergingShuttle`
- `internal/shedadapters#spentBounces`
- `internal/shedadapters#belowBounces`
- `internal/shedadapters#seamLog`
- `internal/shedadapters#assertJudgeDegraded`
- `internal/shedadapters#requireMatches`
- `internal/shedadapters#requireSpawns`
- `internal/shedadapters#requireFileAbsent`
- `internal/shedadapters#requireDecisionEscalation`
- `internal/shedadapters#requireEscalation`
- `internal/shedadapters#requireNoEscalation`
- `internal/shedadapters#requireEscalationState`
- `internal/shedadapters#requireReasonContains`

**Intent:** Give `internal/shedadapters` its rig file set (D3): `internal/shedadapters/bouncer_fixture_test.go` as the Bouncer rig, and one file for the fixture writers and archive assertions now cloned across files.

`internal/shedadapters/roundfiles_test.go` (new) is `untagged`: a support-only file of package `shedadapters` that declares no test function.
The listed ledger, review, round, verdict, escalation and decision writers, from `bouncerLedgerContent` through `recordDecision`, and the archive assertions, from `requireArchived` through `stampedSiblingCount`, move into it unchanged.
The listed Bouncer builders, harnesses, shuttle fakes, `Bounces` seam fakes, seam log and `require` assertions, from `decisionBouncer` on, move into `internal/shedadapters/bouncer_fixture_test.go` unchanged.
Each keeps its doc comment; a move within package `shedadapters` changes no caller.
Each file's header comment says what it holds and that a test needing a new helper of that kind adds it there.

The rigs fold the standing fakes, `internal/testkit/shedfake`'s among them, and add no new kind of stand-in.
The clones the move gathers side by side, such as the several ledger builders, fold into one each in the package's cut card, once the tests that call them have shrunk.
