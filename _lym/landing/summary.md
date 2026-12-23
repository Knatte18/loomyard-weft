# Trim the fabriccli tier0 tests to the guards the package owns

The tier0 tests of `internal/fabriccli` now hold only what guards a costly break.
A test stays when it alone catches a break that loses work, lands an unchecked change, pushes to the wrong place,
removes a pair in use, or writes a wrong record or run state.
Tests of output fields, help text, argument counts and call order go.
No production code changes, and the tests that run git are untouched.

| `internal/fabriccli` | Before | After |
|---|---|---|
| Production lines | 5154 | 5154 |
| Test lines | 7614 | 5649 |
| Top-level tests | 37 | 23 |
| tier1 git calls | 2733 | 2733 |

## What stays

- `TestChangeAnchor`: 13 refusals of a move, each touching nothing;
  the two cases where a worktree another machine owns may still move;
  and that a change record left standing starts no dobby.
- `TestRemover`: a pair owned elsewhere is removed here only, also when its worktree is gone;
  a failed reconcile removes nothing; and a busy pair is refused.
- `TestSandboxedRoleGuard`: without its help and no-parent cases, the repeated reader forms and the refusal wording.
- `TestHibernateEndedPhases_AreTheEnginesTerminalPhases`, `TestMergedPRAt` and `TestSameRepoHeads`: unchanged.

## What goes

| Deleted test | What covers it, or why it needs nothing |
|---|---|
| `TestRemoveVerdict` | the outcomes that guard a risk are rows of `TestRemover` |
| `TestCloneDestination` | the clone cases of `TestSandboxedRoleGuard` use an absolute and a relative `--into` |
| `TestCommand_VerbDeclarations` | `TestCLITree_EveryCommand` checks every command's summary; the other check was that `commit` has no `--message` flag |
| `TestCommand_RefusesBeforeAnyHubWork` | usage refusals that stop before any hub work; `TestSandboxedRoleGuard` drives the path-flag refusal from a task session only |
| `TestHibernateDaemonLive` | nothing covers the reading of the request file; the refusal itself is a row of `TestChangeAnchor` |
| `TestStartDobbiesThroughBeamStart` | arguments and error text of a dobby start |
| `TestCommand_EveryVerbRejectsExtraPositionalArgs` | argument counts |
| `TestOkWithRecord_SuccessShape`, `TestErrWithRecord_FailureShape`, `TestErrConflictsWithRecord_ConflictEnvelopeShape`, `TestRemoveFields` | output fields |
| `TestReconcileReport`, `TestWriteMergeEnvelope`, `TestWebsterInFlightWarnings` | output fields, exit codes and warnings |

## Design decisions

- Two cases stay beyond the planned list, because no other test holds them:
  - The wait in `TestChangeAnchor`.
    A move ends the dobby's processes, so it must first wait out running passes and view actions, take the parent lock,
    and spare pushes, syncs and the orch.
    Otherwise it cuts a write or a push short, which loses work.
  - The diverged branch in `TestRemover`.
    A pair whose records differ from origin is not removed, also when a gone and a busy branch are listed first.
    Otherwise the removal loses records.
- `TestRemover` no longer covers the settling of an unfinished teardown of a gone pair.
  `TestCommand_RemoveScenario` drives it through the command.
- Accepted loss: a changed message, output field, flag default or argument count in this package can now land with no tier0 test failing.
- `docs/benchmarks/test-redundancy.md` still lists four of the deleted tests.
  It is generated output of an earlier measurement and already names tests that no longer exist, so it is left as it was.

## Not run

The changed tier0 tests are compiled and vetted, but were not run while this was written.
No fault was put into the code to see the kept tests fail.

## Merge danger

**Door:** two-way
**Blast radius:** fabriccli
