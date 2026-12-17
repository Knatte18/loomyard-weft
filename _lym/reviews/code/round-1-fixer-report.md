---
dispositions:
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The lease is taken before OpenHostGit, as proposed. A tented process does take the records write lock (a webster verb's fabric sync runs the commit flow), so that case is real. Instead of opening the HostGit after that lock, which the flows' own later acquisitions of it would block on, the runner's shell is ended when the lock is held by another process, and the next git starts a new one."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "A start failure is wrapped in an error type of its own, not in fmt.Errorf: the proposed wrap would still render the inner GitError as `git : exit 125`."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed-differently
    reason: "The proposed comment names gitexec.RunWrapped, which this round removed, so the comment states what the field takes and answers."
  - id: F11
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- **F2:** `HostGit.asRefusal` also maps a `*FreezeRefusedError` whose output holds tenter's approval refusal, through the new `tenting.RefusesPolicy`.
- **F4:** `webstercli` reset takes the state-mutation lease before the host git opens.
  It suspends the runner before the records push, and `lockHostRecords` suspends it before waiting for a holder.
- **F5:** `gitexec.NewRunner` takes a start limit, set from the new `Confinement.StartLimit`.
  A shell not ready in time is killed and reports `tenting.ErrCheckTimedOut`.
- **F6:** a failed start names the runner's start and no git command.
- **F7:** `Runner.Run` stats `cwd` before building the script.
  The finding holds for fewer calls than it says: for most commands the config listing already fails on a missing directory, and a `git config` call reaches the script.
- **F8:** a shell started outside the freeze verb is replaced by one under it at the first `Run` after a start registers.
- **F9, F10, F11:** comment corrections.
- **Gate failure outside the review:** the guard `TestTestOnlyCode_EveryProductionFunctionIsReachableFromAMain` failed, because the range's first commit removed the last production callers of `gitexec.RunWrapped` and `gitrepo.NewConfined`.
  Both are removed, with the `wrap` parameter only they used and the `gitexec.RunWrapped` token in `cmd/lym/tierpurity_test.go`.
  Their tests now run through a `Runner`, and the duplicate `RunWrapped` rows are dropped.

Under the last commit, `lym gate test --guards` passes on `gitexec`, `gitrepo` and `fabricengine`, and tier 1 passes on those and `webstercli`.

## Start count

A host step now makes a second tenter start in two cases: another process holds a lock the step must wait for, or a git-checking start registers mid-step.
The run's one-start-per-step line should be read with those two exceptions, or the parent should say otherwise.

## Red checks

Each was broken in the tree, failed, and was restored.

- `TestRunner_RunsTheWrapperUnderTenterFreeze/AShellStartedBeforeTheStart`: with the refreeze removed, the commit ran and returned nil.
- `TestRunner_StartsGitThroughTheWrapperWithLymsOverrides/ARunnerWhoseShellIsNeverReadyGivesUpAtItsStartLimit`: with the limit stretched, the error did not match `ErrCheckTimedOut`.
- `TestRunner_StartsGitThroughTheWrapperWithLymsOverrides/ARunnerRunsEveryCommandThroughOneWrapperStart`: without the `cwd` stat, exit 126 came back; with `Suspend` doing nothing, the start count stayed 1.
  The first version of the `cwd` assertion passed with the stat removed, and was corrected to use a `config` call.
- `TestHostGit_RunsEachOperationOnTheOwnBranchUnderThePolicy/RefusesWhileThePolicyIsMissingOrUnapproved`: without the freeze-refusal case, the policy refusal was missing.

Not covered by a test: the lock waits that end the shell (records write lock, correspondence index, records fetch), the lease order in reset, and the retry after a refused freeze.
A `go test` binary runs no git under the freeze verb in `fabricengine`, so the hang these prevent does not reproduce there.

## Self-check

- fix-code-consistency, MEDIUM (the records pull's fetch waits for the remote-refs lock under a running shell): fixed.
  The shell is ended when the lock is held; a holder that takes it between that check and the fetch is still waited for under a running shell.
- fix-code-consistency, LOW (comments still promise one tenter start): fixed.
- fix-code-correctness, LOW (a mid-step start timeout says nothing changed): fixed, the wording now applies only at the open.
- fix-proposal, LOW (a refused mid-step restart leaves the runner broken): fixed.
- Raised by fix-code-correctness outside its lens (the correspondence-index lock has the same wait): fixed.

## Disputed

## Deferred

## Rulings
