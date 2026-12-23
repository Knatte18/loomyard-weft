# Trim the fabriccli tier0 tests to the guards the package owns

The tier0 tests of `internal/fabriccli` now hold only what guards a costly break.
A test stays when it alone catches a break that loses work, lands an unchecked change, pushes to the wrong place,
removes a pair in use, or writes a wrong record or run state.
Tests of output fields, help text, argument counts and call order go.
No production code changes, and the tests that run git are untouched.

| `internal/fabriccli` | Before | After |
|---|---|---|
| Production lines | 5154 | 5154 |
| Test lines | 7614 | 5701 |
| Top-level tests | 37 | 23 |
| tier1 git calls | 2733 | 2733 |

## What stays

- `TestChangeAnchor`: 13 refusals of a move, each touching nothing;
  the two cases where a worktree another machine owns may still move;
  that a move waits out passes and view actions and takes the parent lock before it ends a dobby;
  that a failed pass read, parent lock or dobby end stops the move;
  and that a change record left standing starts no dobby.
- `TestRemover`: a pair owned elsewhere or ended is removed here only, also when its worktree is gone;
  a failed reconcile removes nothing; and the removal asks the teardown to refuse a busy pair.
- `TestSandboxedRoleGuard`: without its help and no-parent cases, the repeated reader forms and the refusal wording.
- `TestHibernateEndedPhases_AreTheEnginesTerminalPhases`, `TestMergedPRAt` and `TestSameRepoHeads`: unchanged.

## What goes

| Deleted test | What covers it, or why it needs nothing |
|---|---|
| `TestRemoveVerdict` | rows of `TestRemover` hold the pairs owned elsewhere or ended and a diverged branch of the pair's own; nothing holds the refusal for a diverged shared branch (see below) |
| `TestCloneDestination` | the clone cases of `TestSandboxedRoleGuard` use an absolute and a relative `--into` |
| `TestCommand_VerbDeclarations` | `TestCLITree_EveryCommand` checks every command's summary; the other check was that `commit` has no `--message` flag |
| `TestCommand_RefusesBeforeAnyHubWork` | no kept test checks these refusals through their verbs: the worktree-context refusal of a verb other than `push`, the usage refusals of `clone` and the extra argument of `merge --continue`; the loss is accepted because each only stops a malformed call, and `internal/fabriccore`'s clone table still holds the rules for `--single-repo` and `--discard-work` |
| `TestHibernateDaemonLive` | nothing covers the reading of the request file; the refusal itself is a row of `TestChangeAnchor` |
| `TestStartDobbiesThroughBeamStart` | nothing checks that the prime's dobby starts under `root`, that one failed start does not stop the others, or the error text |
| `TestCommand_EveryVerbRejectsExtraPositionalArgs` | argument counts |
| `TestOkWithRecord_SuccessShape`, `TestErrWithRecord_FailureShape`, `TestErrConflictsWithRecord_ConflictEnvelopeShape`, `TestRemoveFields` | output fields |
| `TestReconcileReport`, `TestWriteMergeEnvelope`, `TestWebsterInFlightWarnings` | output fields, exit codes and warnings |

## Design decisions

- Four guards are kept in `TestChangeAnchor` and `TestRemover` because no other test holds them:
  - The wait before a move.
    A move ends the dobby's processes, so it must first wait out running passes and view actions, take the parent lock,
    and spare pushes, syncs and the orch.
    Otherwise it cuts a write or a push short, which loses work.
  - The diverged branch of a removal.
    A pair whose records differ from origin is not removed, also when a gone and a busy branch are listed first.
    Otherwise the removal loses records.
  - The ended pair of a removal.
    An ended run's pair is removed here only, also when its worktree is gone and the local board reads it done.
    Otherwise the ordinary removal can clear or rewrite the board claim, a wrong board record.
  - The failed steps of a move.
    A failed pass read, parent lock or dobby end stops the move.
    Otherwise the move runs beside a live dobby or another holder of the lock, which loses work.
- Of the settling of an unfinished teardown of a gone pair,
  `TestCommand_RemoveScenario` drives only the successful case through the command.
  No test now checks that a failed settling is an error naming the re-run,
  that with no pending record the pair-not-found refusal stands, or that without `--remote` nothing is settled.
- Accepted loss: these behaviours can now break with no tier0 test failing.
  - A failed move starts the dobbies it ended again, and a failed prime move starts the Slack relay again.
  - A move that changes nothing ends no dobby, and printing the anchor changes nothing.
  - A message, output field, flag default or argument count stays as it was.
- `docs/benchmarks/test-redundancy.md` still names five of the deleted tests.
  It is generated output of an earlier measurement and already names tests that no longer exist, so it is left as it was.
- `docs/research/no-fake-other-modules.md` and `docs/research/test-cut-fault-study.md`, with their index entries,
  record what this change does to their findings.
  The fault study is marked acted on, with its two `internal/websterengine` rows still to be added.

## To check by hand

- `internal/fabriccli/remove.go`, `stoppedRemoveRefusal`: a diverged shared branch (Bolt, or the prime's records)
  must still stop a removal.
  No test of `lym fabric remove` now fails if shared branches are ignored.
- `internal/fabriccli/anchor_test.go`, `TestChangeAnchor`: that the failed-step subtest catches a move
  that goes on after a failed pass read, parent lock or dobby end.
  With the lock error ignored, the test fails through a panic on the nil release, not through its own assertions.
- `internal/fabriccli/anchor_test.go`, `TestChangeAnchor`: that the wait subtest catches a move that skips the pass check,
  which needs the fake to report a view action only after the pass readings are over.
- `internal/fabriccli/remove_test.go`, `TestRemover`: that both ended-pair rows hold the local-only removal.

A fault was put into the code for the wait, for the failed pass read, parent lock and dobby end,
and for the ended pair, and each of those tests failed.
No fault was put in to see the other kept tests fail.

## Merge danger

**Door:** two-way
**Blast radius:** fabriccli
