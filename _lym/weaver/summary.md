# Plan: tent grants from a fixed system read, private writes and the caches the tools name

## Batches

- `01-langtable-tent-block`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/langtable/langtable.go`
  - Pattern departures: none
- `02-agent-cache-policy`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/shuttleengine/tenter_test.go`, `internal/tenting/agentcache.go`, `internal/tenting/tenting_test.go`
  - Pattern departures: none
- `03-operator-refusals`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/shuttleengine/tenter.go`
  - Pattern departures: none
- `04-tent-settings`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/tenting/agentcache.go`, `internal/tenting/tenting_test.go`
  - Pattern departures: none
- `05-resolved-path`: done after 1 attempt(s)
  - Files changed outside its targets: none
  - Pattern departures: none
  - Signature changes: internal/shuttleengine#startTentSession: (t *testing.T, cfg Config, tenter string, accounts *scriptedTentAccounts, path func() string) (string, string, string, error) -> (t *testing.T, cfg Config, tenter string, accounts *scriptedTentAccounts, home func() (string, error), path func() string) (string, string, string, error) (the helper already took home, which its callers need to find the agent cache the start made, so path is added beside it)
- `06-npmrc-probe`: done after 1 attempt(s)
  - Files changed outside its targets: none
  - Pattern departures: none
- `07-codex-agent-cache-root`: done after 2 attempt(s)
  - Files changed outside its targets: none
  - Pattern departures: none

## Integration suite triage

The plan-level verify failed once and passed on its rerun, so these identities are flaky:

- `github.com/Knatte18/loomyard/internal/hubreconcile.TestEnsure_AFailedBoardWriteIsRestoredAndCommittedLater`
- `github.com/Knatte18/loomyard/internal/hubreconcile.TestEnsure_CommitsAPrimeFoldOnTheNextWalkWhenItsCommitIsRejected`
- `github.com/Knatte18/loomyard/internal/hubreconcile.TestEnsure_FirstConfigWriteMarksEveryReinterpretationAndMailsNothing`
- `github.com/Knatte18/loomyard/internal/hubreconcile.TestEnsure_UnpushedHubWideCommit/ReplayedOverAnUpstreamMovedOnOtherPaths`
- `github.com/Knatte18/loomyard/internal/hubreconcile.TestEnsure_UnpushedHubWideCommit/LeftUnstampedOverAnUpstreamThatChangedTheSameFile`
- `github.com/Knatte18/loomyard/internal/hubreconcile.TestEnsure_FoldsThePrimesConfigIntoTheBoard`
- `github.com/Knatte18/loomyard/internal/hubreconcile.TestEnsure_LeavesAPrimeBeamFileItMustNotCommitInto/MidMerge`
- `github.com/Knatte18/loomyard/internal/hubreconcile.TestEnsure_LeavesAPrimeBeamFileItMustNotCommitInto/UntrackedFile`
- `github.com/Knatte18/loomyard/internal/hubreconcile.TestEnsure_LeavesAPrimeBeamFileItMustNotCommitInto/UnparseableFile`
- `github.com/Knatte18/loomyard/internal/hubreconcile.TestEnsure_LeavesAPrimeBeamFileItMustNotCommitInto/UncommittedEdit`
