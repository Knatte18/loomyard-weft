```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, meaning everything the diff's changes force outside the lines it touches.

## List: per change, the affected set

1. **Review mark: "nothing of a review pair reaches origin"**
   - Covered: `PushPairAnchored`, `coalescePushSides`, pusher start, `TipsOnOrigin`, origin-reconcile targets, `RemovePair`/`EndSession`, `RemoveOrphanPair`, batten cancel, batten cleanup, `ClearDoneRun`, `spawnPairPush`, the catch-up push (through `PushRun`), and code-tip pushes.
   - Not covered:
     - `lym fabric cleanup --apply --remote` (F1)
     - owner archive and hand-over (F2)
     - re-adopt of a gone pair (F3)
     - the runfsm records read (F4)
     - tender's owed-push read (F9)
2. **`RunView.NoSlot`, `TaskView.Review` and the start order**
   - Covered: `startReady`, `slotsTaken`, `slotPrecheckOf`, the `dobbyengine` doc and the overview.
   - Not covered: `BuildView` waiting list (F5), in-flight first passes (F6), the `RunView.NoSlot` field comment (F10).
3. **Origin-record shape (`review`)**
   - Covered: `fabriclayout` and the `fabriccore` add rule and its test.
   - Not covered: pairs already made by the old verb (F7).
4. **`prreview`, `prcli` and the review-pair record removed**
   - Covered: `main.go`, sandbox coverage, README, overview, `PATTERN-cli-cobra`, `PATTERN-pair-remote`, `lymdirs`, `running-tests.md`, and the orphan comments. `RolePRReviewer` is still used by `landingshed`. No live reference remains; the hits under `docs/research` are historical.
   - Not covered: the generic orphan notice text (F8).
5. **`sampler.land`**
   - Covered: template, config, doc, configreg test, recipe and its comments, recipe test, overview.
   - Not covered: the weaving glossary (F11).
6. **`origin_branch` and `review_pull_request`**
   - Covered: payload keys, replay, run lock, normalisation, boardcli `Use` line and doc.
7. **`SamplerDeps.SubjectGone`**: covered (wiring, the `envkit` nil-legal list, the unset-seam test comment).
8. **`IsReview` in cancel**: the code is covered; the help text is not (F12).
9. **`parentMergeBase`**: covered for the review base, the code subject and the tree scope.
10. **PATTERN**: the index line and background file are updated. No declared-changes list was rendered, so nothing there to check. The background's "no verb archives or deletes" sentence is false (F1, F2).
11. **Commit trailers**: the `Loosened-Check` trailers name the removed assertions. No `Pattern-Departure` trailer is needed or present.
12. **Stencils**: the sampler stencil is unchanged, and the filed task body carries the review wording. No finding.

## Findings

**F1. BLOCKING, design: `pattern/PATTERN-pair-remote.md:95`, site `internal/fabricengine/cleanup.go`**
- `lym fabric cleanup --apply --remote` can delete the author's records branch on origin.
- It finds orphans by branch name: any local records branch whose code worktree is gone. It never reads the review mark.
- A review pair's local records branch carries the author's name, such as `hanf/login-weft`. Once the pair's code worktree is removed by hand, the sweep archives origin's tip of that name and deletes it there.
- The lease is taken on the origin tip the sweep itself read. The doc comment says a diverged origin tip gets its own archive tag, so divergence does not protect the branch.
- The new PATTERN text says "no verb archives or deletes a branch on origin for it".
- Evidence: the `Cleanup` doc comment, `readCleanup` and `readUnderLock` in `cleanup.go`; help text in `internal/fabriccli/fabric.go`, "Reach for it after pairs were removed by hand". I did not run it.
- Fix direction: skip or handle locally a records branch that belongs to a review. The mark must be readable once the code worktree is gone, from the records branch's own origin record or the board's `origin_branch`.

**F2. MEDIUM, design: `internal/fabricengine/ownerarchive.go` (`ArchiveOwnerTips`)**
- The owner archive pushes a review pair's tips to origin as `archive-owner/` tags.
- `internal/beamcli/ownerarchive.go` passes every listed run's pair, reviews included. `pairteardown.HandOver` archives through `HandOverTips` the same way.
- Only `RemoveOrphanPair` got a review guard. `PATTERN-pair-remote.md` says "nothing of it goes to origin".
- Evidence: `internal/beamcli/ownerarchive.go:20-55`; `internal/pairteardown/handover.go`, `HandOver`.

**F3. MEDIUM, design: `internal/battencli/readopt.go:82`**
- Re-making a gone review pair judges it against the author's records branch.
- The add passes `AdoptLocal` and `AdoptOnly` but no `OriginBranch`, so `readBranches` skips its new short-circuit and probes origin for the records branch name.
- If origin holds the author's branch of that name, the probe compares it with the hub's own fork. Its doc says a true divergence is refused with `*ErrRemoteLeftover`, so the review cannot resume.
- Evidence: `internal/fabricengine/add.go:342`; `internal/fabricengine/remoteleftover.go:94-113`.

**F4. MEDIUM, design: `internal/pairteardown/runread.go:159`**
- A review cancelled with its pair kept stops reading as cancelled.
- `runfsm.Derive` treats a cancelled record as a crash leftover when `TaskBranchOnOrigin` is false. That value comes from `FetchedTaskBranchOnOrigin`, which looks for the slug's own branch names.
- For slug `login` over `hanf/login` it reads false, so the run derives as no run and `PairKept` is lost. The dobby's kept-pair notice then omits the pair.
- The diff fixed the same question in `cleanup.go` and `cancelcmd.go` but not here.
- Evidence: `internal/runfsm/state.go:115`; `internal/fabricengine/snapshotorigin.go:242`; `internal/dobbyengine/leftover.go:112`.

**F5. MEDIUM, consistency: `internal/dobbyengine/view.go:225-240`**
- The waiting view contradicts the new start rule.
- `BuildView` marks a released review `AtMaxRuns` or `AtHubMaxRuns` when the caps are full, though the dobby starts it past both. It also takes a slot off the count for each review, so a later task can show as capped when it is not.
- The overview renders these as the reason the task waits.
- Evidence: `view.go` never reads `task.Review`; `internal/battencli/overviewdobby.go:180-187`.

**F6. MEDIUM, design: `internal/dobbyengine/starts.go:590-594` (`runsInFlight`)**
- A review's first pass takes a slot on later ticks until its run is listed.
- The start leaves `running` unchanged, but the next tick counts every first flight not yet listed. `flight` carries no review flag.
- With `beam.max_runs: 1`, the queue is held meanwhile. This contradicts the changed doc, "A review takes no slot".

**F7. MEDIUM, design: `internal/pairteardown/leftover.go:68-85`**
- Review pairs made by the old verb lose their protection on upgrade.
- They carry no mark and no board entry, and the review-pair record is no longer read. Once idle past the grace they are archived and removed as ordinary orphans, even with the pull request open.
- The ordinary removal pushes the records branch under the author's name, which the deleted doc named as the reason for the local removal.
- The only safeguard is a manual step in the change description, and it mentions only the archived tips, not that push.
- Evidence: the deleted `internal/prreview/doc.go`; `_lym/landing/summary.md`, "Merge danger".

**F8. LOW, consistency: `internal/dobbyengine/orphan.go:132`**
- The orphan notice is wrong for a marked review pair whose entry left the board.
- It says the branches are "kept under archive tags", but that removal keeps only local snapshot and set-aside tags.

**F9. LOW, consistency: `internal/tendercli/deps.go:151`**
- A tender resume reads every review pair as owing a push, since `RunCommitsAhead` has no review check and the pair always holds unpushed records.
- `SpawnPairPush` then starts nothing for it, and the resume report still lists `pair:<slug>` as spawned.
- Evidence: `internal/tenderengine/resume.go:305` and `:340`. I inferred the report line from `recordSpawn`.

**F10. LOW, consistency: `internal/dobbyengine/passes.go:98`**
- The `NoSlot` field comment names only a pawl run and a parked run. Reviews now set it too.

**F11. LOW, consistency: `docs/reference/weaving-glossary.md:114`**
- The glossary describes the sampler config as `sampler.agent` and `sampler.code_review` only, and omits `sampler.land`.

**F12. LOW, consistency: `internal/battencli/cancelcmd.go:66` and `internal/fabriccli/fabric.go` (remove help)**
- The help says `--remove` archives and deletes the task branch on origin, and that `lym fabric remove --remote` deletes origin's branches. For a review neither happens.
- `fabric remove --remote` also drops the flag without filling `remote_skipped_reason`, which its help promises for the other local removals.
- Evidence: `internal/pairteardown/removal.go:60`; `internal/fabriccli/remove.go:104-113`.

## Tool calls

1. Grep for callers of `RunCommitsAhead`, `FetchedTaskBranchOnOrigin`, `RolePRReviewer` and `AdoptOnly`, plus `weftLiveness` and the run reader's owed-push seam. My context had the definitions but not these callers or the records probe.
2. Read `landnotice.go`, the readers of `PairKept` and `Landed`, and the `fabric` help line numbers. My context lacked who consumes the landed and kept-pair facts.
3. Read `internal/tendercli/deps.go`, `internal/tenderengine/resume.go`, `internal/fabricengine/cleanup.go`, the code-tip read and the `fabric` remove and cleanup help. They are one hop past call 1 and were not in the manifest.

I created no throwaway repository.
