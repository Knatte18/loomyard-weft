---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/codetipsettle.go#fetchFailure
    summary: A fetch that timed out or stalled is classed as a local failure with fsck advice whenever the later ls-remote answers, so a first pass on a flaky link becomes a refused start instead of an origin wait
    fix: "In fetchFailure, before the ls-remote probe, return fetchErr unchanged when gitexec.IsTransportFailure(fetchErr) holds. gitrepo.Repo.Fetch wraps the *gitexec.GitError of a timed-out run with %w, so errors.As inside IsTransportFailure reaches its Timeout. This also skips the second remote wait the probe adds when origin is silent. Add a sentence to the fetchFailure doc comment saying a fetch that failed on its transport is returned as it is."
  - id: F2
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/fabricengine/bolt.go#pullFetched
    summary: The catch-up's Bolt pull runs before the run fetch and still classes every failed fetch as BoltSkipFetchFailed, which pullBoltForCatchUp maps to ErrOriginUnreachable, so a corrupt object the Bolt fetch meets is still reported as an unreachable origin
    fix: "In Bolt.pullFetched, when fetchErr is non-nil and an upstream exists, pass it through fetchFailure(b.path, fetchErr). When the result wraps ErrFetchFailedLocally, skip with a new fabriclayout BoltSkip value for a local fetch failure whose detail is that error's text, and keep BoltSkipFetchFailed with the reachable-remote wording otherwise. pullBoltForCatchUp in internal/battencli/catchup.go then reaches its default branch for the new value and returns the error naming the detail, not ErrOriginUnreachable. Unverified: that the Bolt checkout shares the records store's object store (catchup_integration_test.go:52 says it shares its config), and every reader of BoltSkip values, which the fixer must grep for and keep correct."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/battencli/catchup_integration_test.go#TestHubCatchUp
    summary: The records-store path, FetchRecords failing while origin answers on a corrupt records ref, has no test, and the new row never asserts the ErrFetchFailedLocally sentinel the doc comments promise
    fix: "Add a TestHubCatchUp row that commits on h.PairRecordsSibling(\"alpha\"), empties that commit's loose object with emptyLooseObject, sets t.Setenv(\"BOARD_SKIP_GIT\", \"1\") unless F2's fix makes the Bolt pull report the same error, and asserts the error wraps fabricengine.ErrFetchFailedLocally, does not wrap dobbyengine.ErrOriginUnreachable and names refs/heads/ plus fabriclayout.RecordsBranchName(alpha.Branch). In the existing empty-object row, add an errors.Is(err, fabricengine.ErrFetchFailedLocally) assertion. Unverified: that the records sibling's fetch fails on an empty tip object the way the code worktree's does."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/battencli/catchup_integration_test.go#TestHubCatchUp
    summary: The fsck fallback of fetchFailure, taken when origin answers and every tip reads, and the refs/remotes half of the unreadableTips scan have no test row
    fix: "Add one row where origin answers and the tip commit reads but its tree object is emptied with emptyLooseObject (sha from git rev-parse <tip>^{tree}), asserting the error wraps fabricengine.ErrFetchFailedLocally and holds \"fsck\". Extend the records-ref row of F3, or add a row, that empties the object a refs/remotes tracking ref names, asserting the error names that refs/remotes/ ref. Unverified: that git fetch fails on an emptied tree object reachable from a local tip."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md
    summary: "The summary says dobby treats PassExitCatchUpRefused like the origin-wait code, but firstPassExited owes the catch-up only for PassExitOriginWait and reads any other exit of a first pass as a refused start"
    fix: "In the What changes bullet on internal/battencli/catchup.go, replace \"Dobby treats that code like the origin-wait code: it counts no failing pass and keeps the catch-up owed.\" with \"Dobby counts no failing pass on that code and owes the catch-up; a first pass that exits with it is a refused start, as a corrupt repository needs the operator before the task starts.\""
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/catchupwait.go:23
    summary: The CatchUpWaitFailed doc lists its causes as a skipped Bolt pull or a failed push or hand-over, and leaves out the run fetch that now fails in the local repository
    fix: "Reword the comment above CatchUpWaitFailed to: \"CatchUpWaitFailed means any other failure, such as a skipped Bolt pull, a run fetch that failed in the local repository, or a failed push or hand-over.\""
---

### [MEDIUM] A timed-out fetch is classed as a local failure

**Location:** `internal/fabricengine/codetipsettle.go#fetchFailure`

**Issue:** `fetchFailure` decides the class from the `ls-remote` probe alone.
`gitrepo.Repo.Fetch` returns a `*gitexec.GitError` with a non-zero `Timeout` when the fetch outlived its deadline or stalled (`internal/gitrepo/pull.go:59-61,84-85`, `internal/gitexec/gitexec.go:405-406`), and `gitexec.IsTransportFailure` already reads that as a transport failure (`internal/gitexec/transport.go:114-123`).
A small `ls-remote` that answers right after a stalled fetch wraps the stall in `ErrFetchFailedLocally` with `fsck` advice.
The pass then exits `PassExitCatchUpRefused`, and `firstPassExited` (`internal/dobbyengine/starts.go:401-424`) turns a first pass with that exit into a refused start, where `PassExitOriginWait` would have owed the catch-up.
When origin is silent, the probe also stalls again after the fetch already stalled, doubling the wait of each catch-up try.

### [MEDIUM] The Bolt pull still names origin for a local fetch failure

**Location:** `internal/fabricengine/bolt.go#pullFetched`

**Issue:** The catch-up runs `PullBolt` before `FetchRun`.
`Bolt.pullFetched` (`internal/fabricengine/bolt.go:330-334`) skips every failed fetch as `BoltSkipFetchFailed` with "re-run the command once the remote is reachable", and `pullBoltForCatchUp` (`internal/battencli/catchup.go:183-184`) maps it to `dobbyengine.ErrOriginUnreachable`.
A corrupt object the Bolt fetch meets therefore still refuses the pass with "origin is unreachable", the outcome the board entry asks to end.
The reported case, a corrupt code-store tip, is fixed; this step of the same catch-up is not.

### [MEDIUM] The records-store path and the new sentinel are untested

**Location:** `internal/battencli/catchup_integration_test.go#TestHubCatchUp`

**Issue:** The new row empties only the code worktree's tip (`catchup_integration_test.go:114-129`).
`FetchRecords` is the only fetch for a run with no pair here and the first fetch of `FetchPairTips`, and breaking its `fetchFailure` wrap fails no test.
The row asserts only that the error is not `ErrOriginUnreachable` and names the ref, so it passes for any error that does, and the `ErrFetchFailedLocally` contract stated in the doc comments of `FetchPairTips` and `FetchRecords` is pinned nowhere.

### [LOW] The fsck fallback and the refs/remotes scan are untested

**Location:** `internal/battencli/catchup_integration_test.go#TestHubCatchUp`

**Issue:** No test reaches `fetchFailure`'s branch for an answering origin whose tips all read, and dropping `refs/remotes` from the `for-each-ref` arguments in `unreadableTips` fails no test, though the change description justifies scanning both sets.

### [LOW] The change description misstates dobby's first-pass handling

**Location:** `_lym/landing/summary.md`

**Issue:** "Dobby treats that code like the origin-wait code" holds for `passExited` (`internal/dobbyengine/passes.go:462,491`) but not for `firstPassExited` (`internal/dobbyengine/starts.go:411`), where only `PassExitOriginWait` owes the catch-up and a refused catch-up of a first pass is a refused start.

### [LOW] The CatchUpWaitFailed doc omits the new cause

**Location:** `internal/dobbyengine/catchupwait.go:23`

**Issue:** `catchUpWaitReason` now gives `CatchUpWaitFailed` for a run fetch that failed in the local repository, and the constant's doc lists only a skipped Bolt pull and a failed push or hand-over.

## Rejected

- code-correctness F2, a remote-refs lock failure classed as local with fsck advice: `HoldRemoteRefs` waits while the lock is held, so an error from it is a local I/O failure, which the class names truly; its text stays in the error. The lens's proposed fix, scanning only on a `*gitexec.GitError`, would also drop the reported case, since `Repo.Fetch` folds a non-zero exit into a plain error.
- code-correctness F3, the probe doubling the wait when origin is silent: a silent origin makes the fetch time out first, so F1's fix removes the second wait; kept inside F1.
- code-affected-set finding 1, as a defect in `firstPassExited`: a refused start on a corrupt repository is the right outcome, and the transient case that makes it wrong is F1's cause; its claim about the change description is kept as F5. Its blast-radius part is rejected: the changed fabric functions have only battencli callers, and dobby is reached through batten's pass exit codes, which "batten" covers.
- code-scope finding 2, the fsck fallback carrying no git error: `gitrepo.Repo.Fetch` keeps git's stderr out of its error by a test-enforced rule, the fallback still names the reproduction command that prints git's diagnosis, and the reported case, a corrupt tip, is reported with git's own error.

## Focus departures

- "unreadableTips: … Check this against real git behaviour …": real git was driven for an empty loose tip object and an empty origin only. Annotated tags under `refs/heads` or `refs/remotes`, a detached or linked-worktree HEAD and a corrupt tree, blob or ancestor behind an intact tip were judged from the code: the scan reads only `refs/heads` and `refs/remotes` tips with `cat-file commit`, and a corrupt object behind an intact tip falls to the fsck fallback, whose test gap is F4.
