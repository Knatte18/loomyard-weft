# Card 6 — landingcore-prreview-choices

**Create:**
- `internal/landingcore/prreview.go`
- `internal/landingcore/prreview_test.go`
- `plan:internal/landingcore#PRFacts` -> `type PRFacts struct`
- `plan:internal/landingcore#PRAnswer` -> `type PRAnswer struct`
- `plan:internal/landingcore#JudgePR` -> `func JudgePR(f PRFacts) PRAnswer`
- `plan:internal/landingcore#PRWakeFacts` -> `type PRWakeFacts struct`
- `plan:internal/landingcore#PRWakeAnswer` -> `type PRWakeAnswer struct`
- `plan:internal/landingcore#PRWake` -> `func PRWake(f PRWakeFacts) PRWakeAnswer`
- `plan:internal/landingcore#PROpenFacts` -> `type PROpenFacts struct`
- `plan:internal/landingcore#PROpenStep` -> `type PROpenStep int`
- `plan:internal/landingcore#NextPROpenStep` -> `func NextPROpenStep(f PROpenFacts) PROpenStep`
- `plan:internal/landingcore#PRSessionFacts` -> `type PRSessionFacts struct`
- `plan:internal/landingcore#PRSessionStep` -> `type PRSessionStep int`
- `plan:internal/landingcore#NextPRSessionStep` -> `func NextPRSessionStep(f PRSessionFacts) PRSessionStep`
- `plan:internal/landingcore#PRLandingFacts` -> `type PRLandingFacts struct`
- `plan:internal/landingcore#PRLandingAnswer` -> `type PRLandingAnswer struct`
- `plan:internal/landingcore#PRLanding` -> `func PRLanding(f PRLandingFacts) PRLandingAnswer`
- `plan:internal/landingcore#MergeRetryFacts` -> `type MergeRetryFacts struct`
- `plan:internal/landingcore#MergeRetryAnswer` -> `type MergeRetryAnswer struct`
- `plan:internal/landingcore#MergeRetry` -> `func MergeRetry(f MergeRetryFacts) MergeRetryAnswer`
- `plan:internal/landingcore_test#TestJudgePR` -> `func TestJudgePR(t *testing.T)`
- `plan:internal/landingcore_test#TestPRWake` -> `func TestPRWake(t *testing.T)`
- `plan:internal/landingcore_test#TestNextPROpenStep` -> `func TestNextPROpenStep(t *testing.T)`
- `plan:internal/landingcore_test#TestNextPRSessionStep` -> `func TestNextPRSessionStep(t *testing.T)`
- `plan:internal/landingcore_test#TestPRLanding` -> `func TestPRLanding(t *testing.T)`
- `plan:internal/landingcore_test#TestMergeRetry` -> `func TestMergeRetry(t *testing.T)`

**Edit:**
- `internal/landingshed#PRReview.decide`
- `internal/landingshed#PRReview.closeRecordedPullRequest`
- `internal/landingshed#PRReview.openPullRequest`
- `internal/landingshed#PRReview.gateBeforeRestart`
- `internal/landingshed#PRReview.syncText`
- `internal/landingshed#PRReview.wake`
- `internal/landingshed#PRReview.pollStatus`
- `internal/landingshed#PRReview.pollFailure`
- `internal/landingshed#PRReview.gateHead`
- `internal/landingshed#PRReview.judge`
- `internal/landingshed#PRReview.foreignHeadHalt`
- `internal/landingshed#PRReview.haltOnEndedSession`
- `internal/landingshed#PRReview.ensureSession`
- `internal/landingshed#PRReview.endSession`
- `internal/landingshed#sessionStopWanted`
- `internal/landingshed#nextPRWait`
- `internal/landingshed#Finalize.needsGitHubOnDisk`
- `internal/landingshed#Finalize.pullRequestLanding`
- `internal/landingshed#Finalize.landingForDecision`
- `internal/landingshed#Finalize.recordedBeamLanding`
- `internal/landingshed#Finalize.mergeOnGitHub`
- `internal/landingshed#Finalize.mergeRefusalReason`
- `internal/landingshed#Finalize.parentPushBlocks`

**Extends:**
- `internal/landingcore/doc.go`

**Uses:**
- `internal/landingshed/doc.go`
- `internal/landingshed#ResolvePullRequest`

**After:**
- `2-landingcore-finalize-steps`

**Intent:**
Move PR review's wait and session outcomes over the PR state and session facts read (D2's fifth bullet), and Finalize's pull-request landing choices, into `internal/landingcore`.
`landingshed.ResolvePullRequest` stays in `landingshed` as landingshed's one resolver (`PATTERN-landing`, D2); its answer is a fact the core reads, never decided again.

- `PRFacts` carries the PR status (open, closed, merged, draft, approved, changes requested, its head), the record's gated, mailed and continue fields, the task head, dirty, stale text, ended review and whether commits are missing.
- `JudgePR` holds `PRReview.judge`, `sessionStopWanted` and `foreignHeadHalt`: each merged, closed and open answer of `judge` in its order, the stop-wanted rule and the foreign-head rule, each halt keeping its words.
- `PRWake` holds `wake`'s `gateDue` and `mailable`, `pollStatus`'s due and force rule, `pollFailure`'s warn-once-on-transient rule, `nextPRWait`'s doubling between floor and ceiling,
  and `gateHead`'s choices (discard on a moved or dirty head, halting halts, a pass pushes and sets the gated head, a failure mails once per head, else `gateRefusalReason`).
- `NextPROpenStep` holds `decide`, `closeRecordedPullRequest`, `openPullRequest`, `gateBeforeRestart` and `syncText`: beam mode unreadable halts, the resolver's halt halts, not open closes the record,
  merge-at-once is done, the order of hold-while-covered, gate before restart, push, wait or record removal, ready-from-draft, push only at the gated head, and the stale-text warn-once.
- `NextPRSessionStep` holds `ensureSession`, `endSession` and `haltOnEndedSession`: reuse a live strand, resume a recorded session, else start; a transient start failure is an error, any other halts;
  leave the session on cancel or transient; halt when a kept session is not live.
- `PRLanding` holds `needsGitHubOnDisk`, `pullRequestLanding`, `landingForDecision` and `recordedBeamLanding`: each status and record case and the beam cases, in their current order.
- `MergeRetry` holds `mergeOnGitHub`'s squash and retry rule (pending retries, other retries when mergeable now, only before the deadline),
  `mergeRefusalReason`'s text per state, beam, method and at-once, and `parentPushBlocks` (refused halts, owed is transient).

Each function has one tier0 table in `internal/landingcore/prreview_test.go` (tier0, package `landingcore_test`) with literal expected values.
`landingshed` keeps every GitHub call, record read and write, session call and sleep where it is; no `Deps` field changes, and no new test uses `fakePullRequestAPI` or `prSessionWorld` (D4).
A new paragraph in `internal/landingcore/doc.go` names the family.
`internal/landingshed/finalize.go` is not touched.
The six new tier0 tests add under 0.3 seconds to one tier0 run.

**ImpactSummary:** PR review and Finalize's pull-request functions inside landingshed call the core with unchanged signatures; `ResolvePullRequest` and every caller outside landingshed stay as they are.

**Commit:** 6: Move PR review's wait, session and landing choices into internal/landingcore
