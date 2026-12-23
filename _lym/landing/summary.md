# Gather the fabriccli hub tests in one add, push and sync flow

The tests of `internal/fabriccli` that run git over a real hub now hold only what guards a costly break.
Such a break loses work, lands an unchecked change, pushes to the wrong place, removes a pair in use,
or writes a wrong record or run state.
The add, push and sync checks run as one flow over one hub, and the scenarios it replaces are deleted.
No production code changes.

| `internal/fabriccli` | Before | After |
|---|---|---|
| Production lines | 5154 | 5154 |
| Test lines | 5701 | 3152 |
| Top-level tests | 23 | 18 |
| tier1 git calls | 2737 | 1273 |

## What stays

- `TestCommand_PushAndSyncFlow` is the one flow:
  - the bypass push, the prime's push that leaves its code branch alone, the push a held teardown lock skips,
    and the same push once the lock is free, which brings both sides to origin;
  - `add --parent`, the adoption of a live pair from origin,
    and the refusal of an `add` over a local branch or a leftover code branch on origin that holds other work;
  - `checkout` and `reconcile` each refusing an unreachable records origin and leaving no local records branch;
  - `shortname` refusing to replace the recorded name, and `merge-stage` refusing a path with no conflict;
  - with pushes switched off, a push that pushes nothing, and a sync that still commits `_lym`.
- `TestCommand_Anchor`: the move of a pair, and a second clone that integrates the prime's move.
- `TestCommand_CleanupRemoveScenario`: the sweep with GitHub unreachable, with an open pull request,
  and over records branches only origin holds.
- `TestCommand_RemoveScenario`: the refusal of an owed landing, also after a lost ledger, and the dropped landing.
- `TestCommand_CloneFlow`: the whole clone, and the reconcile that leaves a missing binding unrecorded.
- `TestCommand_PullHub`: the wait for the landing's lock, and the stop at an uncommitted change in the prime.
- `TestCommand_HubWithoutItsBoltNamesTheResetClone`: one hub, whose reset compares the trees of rewritten tags.
- `TestAcquireBranchLock_WritesTheLandingsAStandingMarkOwes`: one row per outcome.
- `TestInstallRequiredSeams`: which run status reads as unfinished,
  and a rewind of unreadable status that writes nothing.
  It needs no hub any more and runs at tier0, in `requiredseams_test.go`.
- `TestInProcessPassOf` and `TestLiveUnsparedChild`,
  and `TestReconcileForRemove_FailsWhenTheRecordsRepositoryIsMissing`: unchanged.

## What goes

| Deleted test | What covers it, or why it needs nothing |
|---|---|
| `TestCommand_AddAndReconcileOverOneHub` | the `--parent` step and both `add` refusals moved into the flow; nothing holds a successful `--adopt-local` through the command, the seeding of a hub-wide file from a pair at another anchor, or the reconcile a merge-in runs first |
| `TestCommand_AdoptRemoteWeftScenario` | the live pair and both unreachable-origin steps moved into the flow; `broadflows_test.go` in `internal/fabricengine` holds the adoption by checkout and its rollback, and `broadreconcile_test.go` the recreated records worktree; nothing holds the fork made with no origin remote |
| `TestCommand_CleanHubScenario` | the shortname refusal moved into the flow; the rest checked output fields, flag refusals and a config commit |
| `TestCommand_MergeScenario` | `broadmerge_test.go` in `internal/fabricengine` holds the conflict, the refused conclusion, the abort and the unchanged target; the `merge-stage` refusal moved into the flow |
| `TestCommand_APairWithNoRecordsSiblingIsIncompleteAndRemovable` | nothing covers it; the break is loud and loses nothing |

| Removed steps of a kept test | What covers them, or why they need nothing |
|---|---|
| `TestCommand_PushAndSyncFlow`: the sync field, `status`, `unwire` and a failed push spawn | nothing; output fields, and an unwire that can be run again |
| `TestCommand_Anchor`: the child forked before its parent's move, and the wait for view actions | `TestChangeAnchor` holds the wait over fakes; nothing holds the child's kept anchor |
| `TestCommand_CleanupRemoveScenario`: exit codes, protected entries, `prune`, and a missing or broken origin | the broad flows of `internal/fabricengine` hold prune and the protected branches; the exit codes need nothing |
| `TestCommand_RemoveScenario`: the settling of a gone pair's record, and landings with pushes off | `TestSettleGonePair` in `internal/fabriccore` holds the settling's order; nothing drives it through the command |
| `TestCommand_CloneFlow`: a one-URL clone, a failing hub walk, a rejected board push, a failed config load, and the pull with a failing seam | nothing; each break is a loud failure |
| `TestCommand_PullHub`: the cancelled wait | nothing; a cancelled wait changes no checkout |
| `TestCommand_HubWithoutItsBoltNamesTheResetClone`: the one-repository, unpushed-records and old-layout hubs | nothing; they checked the wording of a refusal, and the kept reset still refuses over work origin lacks |
| `TestAcquireBranchLock_WritesTheLandingsAStandingMarkOwes`: a pruned tracking ref, and commits the repository lacks | the row for commits the parent does not hold has the same outcome |
| `TestInstallRequiredSeams`: unset seams, origin reads and takeover decoding | `TestRequiredSeams_RefuseAVerbBeforeItActs` in `internal/fabricengine` holds the unset seams; nothing here holds the reads and the decoding |

## Design decisions

- Five refusals are kept or added because no other test drives them through their verb:
  `add` over a local branch and over a leftover branch, `shortname` over a recorded name,
  `merge-stage` over a path with no conflict, and `pull --hub` over an uncommitted change.
- The flow lives in `addpushsync_integration_test.go`, since it no longer covers `status`.
- `OnMadeDo` of `internal/testkit/fabrickit`'s seam recorder is deleted: only a deleted step used it.
- Study reports that name deleted tests are records of measured runs and are left as they were.
  The outcomes of `no-fake-other-modules.md`, `test-cut-fault-study.md` and `test-git-call-sources.md`,
  with their index entries, say what this change does to their findings.

## To check by hand

- No fault was put into the production code to see the kept tests fail.
  The steps worth trying are the five refusals above and the two unreachable-origin steps.
- The two git call figures come from two machines: the before run on one, the after run on another.

## Merge danger

**Door:** two-way
**Blast radius:** fabriccli
