# Lens review

Every lens returned a report; each is saved beside this file as `lens-review.lens-<lens>.md`.
Duplicates merged: guard-reach 2 and way-forward 3 (the leased push outside the locks) are one finding, recorded once under guard-reach 2.

- coverage 1 — BLOCKING — fixed as proposed: card 14's guard passes only `commit` and the readers; `push`, `sync` and `pull` refuse inside the code store (they push or move warp, `internal/fabriccli/weft_verbs.go`), and the test gains rows for them.
- coverage 2 — MEDIUM — fixed as proposed: card 8's test gains a subtest where a rewritten `warp_source` off the parent branch makes `HostMergeContinue` refuse with no commit.
- coverage 3 — MEDIUM — fixed as proposed: card 7's test gains a row staging a path holding an untracked nested repository, refused after the add with the index unchanged.
- coverage 4 — LOW — fixed differently: the proposal to log at the daemon was not taken, since the daemon only spawns the detached runner and never learns the outcome D7's line names; the overview's Shared Decisions and card 13 now state why the runner writes the line.
- coverage 5 — LOW — fixed differently: hashing another anchor was not taken; the overview's Shared Decisions now state that the hub's anchor is the hub path, hashed with `Hash8` as reed hashes its anchors.
- coverage 6 — disputed — every fix worse: a private object directory made directly in TMPDIR would bypass `lymtemp`, which `PATTERN-lym-files`' Temp root rule makes the only temp maker (`pattern/PATTERN-lym-files.md`, Temp root); inside a tent `lymtemp`'s run directory lies under the same `lym_temp` grant. The overview's Shared Decisions record it.
- coverage 7 — LOW — fixed as proposed: card 7's `Commit` row asserts the branch reflog in the common dir carries the `lym host run` mark.
- coverage 8 — LOW — fixed as proposed: card 14's `remove` row points `GIT_TRACE2` at a file and asserts no git wrote it.
- row-validity 1 — BLOCKING — fixed as proposed: card 11 lists `TestRunner_StartsSessionsInTenter`, `TestLaunchInTenter`, `TestRevivalLine` and `TestCodeRunConfinement` under Edit and updates their expected lines with the two variables.
- row-validity 2 — MEDIUM — fixed differently: no tenter stand-in, since the row must run under the real policy; card 7 adds the test seam `hostStageHook` (nil in production) with `SetHostStageHook` in `export_test.go`, which the row uses to list the stage directory after the add.
- row-validity 3 — MEDIUM — fixed as proposed: card 8 creates `addBroadMergeTask`, which builds a beam and a `<beam>-merge-in` task whose origin records chain to the parent branch.
- row-validity 4 — MEDIUM — fixed as proposed: card 17 creates `brokerHub.addWorktreeStrand`, adding the merge task's writer strand and the webster pair's Master strand.
- row-validity 5 — MEDIUM — fixed as proposed: card 12 creates `newHostResetFixture` with an origin, a batch and its report, and drops `newResetFixture`.
- row-validity 6 — MEDIUM — fixed as proposed: card 12's row holds the state lease and requires the tented refusal within the row's deadline.
- row-validity 7 — LOW — fixed as proposed: card 14's rows become a subtest of `TestSandboxedRoleGuard`; the new top-level test is dropped.
- row-validity 8 — disputed — premise false: `TestMergePrimitives` calls `t.Parallel()` (`internal/gitrepo/merge_integration_test.go:55`), and Go forbids `t.Setenv` in a parallel test or its subtests, so the tent case cannot be a step there.
- row-validity 9 — LOW — fixed as proposed: card 2's test asserts a marker the wrapper returns as its own variable.
- row-validity 10 — LOW — fixed as proposed: card 7's `ResetMoving` success row states no floor.
- row-validity 11 — LOW — fixed as proposed: card 13's `webster-reset` row pins `PlanReset`'s "the run has no state.json".
- guard-reach 1 — BLOCKING — fixed as proposed: card 8 edits `mergeRun.reader` to share handles whose code entry is the confined handle, `readGuards` to read no HEAD attachment in host mode, and `readDirty`; a row with a detached HEAD still merges onto the own branch.
- guard-reach 2 (with way-forward 3) — MEDIUM — fixed as proposed: card 7's `ResetMoving` takes `ResetMoveOptions` and holds both locks across a leased push (`Push`, `PushLease`) and the swap; card 12 calls it with `Push` and drops its own push.
- guard-reach 3 — LOW — fixed as proposed: card 6 drops the unreachable push-skip arm; push skip leaves `OriginTip` empty and the floor alone counts.
- guard-reach 4 — LOW — fixed as proposed: card 6 answers "" with no floor whatever the origin facts hold, and card 7 reads no origin then.
- guard-reach 5 — LOW — fixed as proposed: card 7 states the prime refusal is a fail-loud wiring guard for `tent-git-shim-broker`.
- way-forward 1 — BLOCKING — fixed differently: the proposed host-shell abort that refuses a non-HEAD `WarpStart` was not taken, since it changes the in-process abort's rule; cards 6 and 8 now name the operator's host-shell `git reset --hard <own tip>` and the removal of `fabric-merge.json`, trusting nothing of the record, and never `merge --abort`.
- way-forward 2 — MEDIUM — fixed as proposed: card 7's `index.lock` refusal names a retry and, with no git running, removing the stale lock from a host shell.
- way-forward 4 — LOW — fixed differently: no embedded copy or new verb, since D7 has the operator copy the shipped policy; card 5's refusal names the file in the loomyard repository at the commit the running lym was built from.
- way-forward 5 — LOW — fixed as proposed: card 5's empty-tenter refusal adds `runBrokered`'s way forward.
- way-forward 6 — LOW — fixed as proposed: card 7's gitlink refusal names the operator's merge from a host shell for a conflicted gitlink.
- way-forward 7 — LOW — fixed differently: `lym beam merge-parent` was dropped as the way forward, and card 8 now names the operator's merge from a host shell, since a task with no parent in its origin record was not filed by that verb.
- way-forward 8 — LOW — fixed differently: no refusal, since a tented writer cannot read the parent branch the host merges; card 14's answer carries a `merged` field naming the branch the host merged.
- way-forward 9 — LOW — fixed as proposed: card 7 gives each stage directory a lock its host run holds, and the sweep in cards 7 and 16 skips a held one.
- forced-edits 1 — MEDIUM — fixed differently: no re-sign of `reportHeadSHA`; card 12 adds `Geometry.NoFollow`, which `reportHeadSHA` reads from the `geom` it already takes, so its caller `resolveResetSHA` is unchanged, and the report's bytes go through `ReadTentFile` and `ParseReport`'s parser.
- forced-edits 2 — MEDIUM — fixed as proposed: card 12 creates `SaveStateNoFollow`, writing through `fabricengine.WriteTentFile`, and states the bound on webster's lock files.
- forced-edits 3 — MEDIUM — fixed as proposed: card 7 places `WriteTentFile` (exported for card 12) in `destroy.go` and `ReadTentFile` in `tentfile.go`.
- forced-edits 4 — MEDIUM — fixed as proposed: card 7 names each `destructiveGuardRecordingExecutors` row with its prefix, and states that `releaseIndexLock` and `SweepHostStageDirs` record nothing.
- forced-edits 5 — LOW — fixed as proposed: card 9 declares `fakeBroker.StartKindWith`.
- forced-edits 6 — LOW — fixed differently: no re-sign arrows; card 8 edits the callers `mergeRun.readConclude`, `readRecorded` and `readLanded` to call a new `mergeRun.hostConcludeAnswer` in host mode, and leaves `readConcludeAnswer` and `readRecordedMergeAnswer` unchanged.
- forced-edits 7 — LOW — fixed as proposed: card 7 moves `pattern/PATTERN-lym-files.md` to Edit and rewrites its opening line; cards 10 and 12 bring the opening paragraphs of `PATTERN-strand-broker.md` and `PATTERN-tent-exits.md` to the new rules.
- forced-edits 8 — LOW — fixed as proposed: card 14 records that a grep of `internal/fabriccli`'s tests finds no test pinning `merge-in`'s help.
- forced-edits 9 — LOW — fixed as proposed: card 15 states the other `ReadParentTips` callers run outside every tent.
- forced-edits 10 — disputed — premise false: `go list -deps ./internal/websterengine ./internal/darnengine` lists no `internal/strandbroker`, so the import makes no cycle; card 10 records it.
