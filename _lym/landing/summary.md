# Commit a tented session's own records on the host through the broker

A session confined by tenter still writes the records store's git itself:
the shipped agent policy grants it write on `objects`, `refs` and `logs` of Bolt's common dir.
This change moves the commits a tented lym verb makes in its own pair's records worktree onto the host,
as a new operation of the strand broker's `git` request.
It is the first step toward closing those grants; the grants themselves stay for now.

## What changes

- **New broker operation `records-commit`.**
  A `git` request may now carry `op: records-commit` with pathspecs, a message and the allow-empty switch.
  The broker acts on the records worktree of the caller's own pair, never one the caller names.
  It admits the commit as it admits a code commit:
  - the own branch is the records branch of the pair's own code branch, read by name, not from HEAD;
  - HEAD must be on that branch, with no merge, rebase, cherry-pick or revert in progress;
  - pathspecs that reach a nested repository or a gitlink are refused;
  - a request with no message, with neither pathspecs nor allow-empty, or with stage or reset fields is malformed.

  The answer carries the new `commit` field, empty when nothing changed and allow-empty was not set.
- **Host side** (`internal/fabricengine/hostrecords.go`).
  `OpenHostRecordsGit` and `ReadHostRecordsFacts` open and read the records worktree,
  sharing code with `OpenHostGit` and `ReadHostGitFacts` through `openHostGitAt`, `readOwnBranch` and `readWorktreeFacts`.
  `runHostRecordsCommit` does the following:
  - refuses linked records git files;
  - stages the pathspecs into the records index through the existing private-copy stage;
  - builds the commit's tree in a private index in the stage directory, over the branch tip;
  - writes the commit with `commit-tree` and moves the branch by compare-and-swap.

  All git that touches the worktree runs under the host git policy.
  Like `git commit -- <paths>`, other staged paths stay staged and out of the commit.
- **Tent side** (`internal/fabricengine/tentrecords.go`, `internal/creelcli/hostrecords.go`).
  `commitOwnRecordsOnHost` routes a commit only when the process carries the tent mark
  and the records worktree is the one of the pair `LYM_WORKTREE` names.
  The routed commits are `CommitRecordsPaths`, `CommitAnchoredPaths` and its trailers form,
  `CommitEmptyWithTrailers`, and the records side of `Fabric.Commit`.
  Every other process and records worktree commits in process, as before.
  `fabricengine` imports neither creel nor the broker.
  `cmd/lym/main.go` installs the committer at start-up: `InstallTentRecordsCommitter(creelcli.CommitRecordsOnHost)`.
- `PATTERN-tent-git-writes` gains a section on the own records commits.
  `PATTERN-strand-broker`, its `PATTERN.md` entry and `docs/overview.md` name the new operation.

## Design decisions

- **Scope.** Only the commits of the session's own pair's records move.
  Several changes are left for later:
  - Bolt board commits;
  - fetches and pulls of the records store;
  - commits a tented verb makes in another pair's records worktree;
  - dropping the `bolt-git-objects`, `bolt-git-refs` and `bolt-git-logs` grants,
    with the matching write probes in the tent check.

  The grants can only go once every records write reaches the host, so they stay untouched here.
- **Locking.** The host takes no records write lock for a records commit.
  The tented verb already holds that lock across its request, so taking it on the host would deadlock.
  The compare-and-swap on the branch tip guards against a writer that skips the lock.
- **One operation.** A single records commit covers all four callers.
  Pathspecs plus allow-empty cover `StageAndCommit`, `CommitPathAllowEmpty` and `CommitEmpty`.
  Building the tree over the tip in a private index keeps the "other staged paths stay out" contract
  `CommitEmptyWithTrailers` documents.
  An empty records commit no longer refuses an index that holds other staged paths, as `CommitEmpty` did.
- **No committer installed.** A tented process that commits its own records with no installed committer
  gets an error naming the lym binary, never a silent in-process commit.
- The shared malformed-request way forward now names "the git shim or a lym verb", since a lym verb also sends requests.

## Tests

- `TestDecide` (`internal/strandbroker/decide_test.go`) adds rows for the records commit:
  - served on the own records branch;
  - refused off it;
  - refused when its pathspecs reach an embedded repository;
  - refused with no message, with neither pathspecs nor allow-empty, and with a reset mode.
- `TestClient_SpeaksTheBrokerVerbs` checks that the answer's `commit` field travels.
- `TestHostGitRequest_ActsOnTheOwnBranchFromItsFacts` (real tenter and host git policy) adds two subtests:
  - one pins that a records commit lands its paths alone on the records branch, leaves another staged path staged,
    lands nothing for unchanged paths, and lands an empty commit with allow-empty;
  - one sets the tent mark and pins that `CommitAnchoredPaths` sends the own pair's commit to the installed committer,
    and that another pair's records commit stays in process.
- `TestSmokeTentedGitReachesTheHostThroughTheShim` adds a subtest:
  a tented `lym fabric commit` lands on the records branch through the daemon and leaves the code branch unchanged.

No test was run while this description was written.

## To check by hand

- `Handler.gitFacts` in `internal/strandbroker/handler.go` picks `OpenHostRecordsGit` and `ReadHostRecordsFacts` for a records commit.
  No handler-level test covers that path; only the smoke subtest above reaches it.
- `commitOwnRecordsOnHost` in `internal/fabricengine/tentrecords.go` returns the error of resolving `LYM_WORKTREE` as a routed failure.
  Check that no caller falls back to an in-process commit on it, and that the error is surfaced rather than swallowed.

## Merge danger

**Door:** two-way
**Blast radius:** records

A tented session running this lym against a creel daemon started by an older lym gets the records commit refused
as an unknown git operation, so its own records commits fail until the daemon is restarted on the new binary.
A revert restores the in-process commits, since the grants are unchanged.
