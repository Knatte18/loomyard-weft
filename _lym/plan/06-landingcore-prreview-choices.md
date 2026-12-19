# Card 6 — landingcore-prreview-choices

**Create:**
- `internal/landingcore/prreview.go`
- `internal/landingcore/prreview_test.go`
- `internal/landingcore#PRFacts`
- `internal/landingcore#PRAnswer`
- `internal/landingcore#JudgePR`
- `internal/landingcore#PRWakeFacts`
- `internal/landingcore#PRWakeAnswer`
- `internal/landingcore#PRWake`
- `internal/landingcore#PROpenFacts`
- `internal/landingcore#PROpenStep`
- `internal/landingcore#NextPROpenStep`
- `internal/landingcore#PRSessionFacts`
- `internal/landingcore#PRSessionStep`
- `internal/landingcore#NextPRSessionStep`
- `internal/landingcore#PRLandingFacts`
- `internal/landingcore#PRLandingAnswer`
- `internal/landingcore#PRLanding`
- `internal/landingcore#MergeRetryFacts`
- `internal/landingcore#MergeRetryAnswer`
- `internal/landingcore#MergeRetry`
- `internal/landingcore_test#TestJudgePR`
- `internal/landingcore_test#TestPRWake`
- `internal/landingcore_test#TestNextPROpenStep`
- `internal/landingcore_test#TestNextPRSessionStep`
- `internal/landingcore_test#TestPRLanding`
- `internal/landingcore_test#TestMergeRetry`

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
