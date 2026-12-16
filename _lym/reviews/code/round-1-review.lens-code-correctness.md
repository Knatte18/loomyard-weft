```yaml
lens: code-correctness
outcome: reported
```

Task: lens code-correctness, stepping through each function and branch the diff adds or changes. I judged from the code as read and ran no tests.

**List: function or branch, case run, verdict**

Filing (`internal/reviewtask`, `internal/reviewcli`)
- `File`, bad model spec, closed, merged or fork PR, taken slug, missing branch, local copy: correct.
- `File`, unknown `--profile`: wrong (F4).
- `File`, all-digit branch name: wrong (F8).
- `File`, target `""`: refused through the empty slug, correct.
- `File`, `SetStatus` fails: the draft is reported, correct.
- `DefaultSlug`, `""`, `hanf/...`, over-long and dotted names: correct.
- `taskFields`/`taskBody`, empty and CRLF description: correct.
- `reviewableHead`, 0, negative, read failure: correct.
- `Head`/`headOf`, nil repo: correct.
- `Standing.Stands`, PR number 0, failed origin read, failed PR read: correct.
- `TaskStands`, absent entry, non-review entry: as documented.

Fabric
- `IsReviewPair`, absent record: false. Missing lock directory: error, wrong in its callers (F3).
- `isReviewSibling`, prime and non-sibling names: correct.
- `PushPairAnchored` guard, marked pair: correct. Pair still being made: wrong (F2).
- `coalescePushSides` guard: correct for a marked pair.
- `TipsOnOrigin`: correct.
- `originTargets` skip, review pair: correct. One damaged ordinary pair: wrong (F3).
- `addOriginRecord`, fresh, adopted with record, adopt-only: correct in itself. Re-adoption from origin loses the mark (F1).
- `readBranches` with `OriginBranch`, author's records on origin: correct.
- `CodeBranchOnOrigin`, `OriginDefaultRef`: correct.
- `FetchDefaultBranch`, rewound default branch: wrong (F10).

Teardown and batten
- `removalOf`, nil seam, landed, cancel, orphan: correct.
- `IsReview`, pair and board entry both gone: wrong answer (F5).
- `RemoveOrphanPair`: correct.
- `teardownPushSeams`, review push: correct. Failed origin read in `level`: F7.
- `landedPairStays`, stands, gone, failed read: correct.
- `hubCancelDeps`, `PairStands`, `discardTaskBranchIfPresent`: correct while the entry or the mark exists, else F5.
- `reviewCreateRefusal`, `reviewedBranch`: correct.
- `seededSettings`, nil settings, own `land: true`, profile underneath: correct.
- `sampler.land` false on a non-review task: wrong (F6).

Dobby, sampler, board, pusher
- `startReady`/`readyReviews`, full hub, held, paused, refused, open front task: correct.
- `startReady`, later tick while a review's first pass is unlisted: wrong (F9).
- `runTakesNoSlot`: correct.
- `samplerRun.subjectGone`/`wake`, nil seam, error, gone, paused: verdicts correct. Slow origin: F11.
- `SubjectGone` wiring: correct.
- `parentMergeBase`, review and ordinary pair: correct.
- `checkReviewFields`, all branches: correct.
- Replay and scope fields: correct.
- `runpusher.start`, review: correct once the mark exists, else F2.

**Findings**

F1. BLOCKING, design. `internal/battencli/readopt.go:81-87` (the mark is set only in `internal/fabriccore/add.go:473-493`).
- Summary: re-making a gone review pair can adopt the author's own pair from origin, with no review mark, and then push to it.
- Case: a review has `origin_branch: hanf/login` and slug `login`, and the author also has `hanf/login-weft` on origin. The run resumes where nothing local names the pair, as after `lym adopt` on another machine.
- Steps:
  1. The `Add` seam passes only `AdoptLocal` and `AdoptOnly`, never `OriginBranch`.
  2. `PairTaskBranchOrOrigin("login")` finds `login`, or `hanf/login` as an other-prefix match with its records held.
  3. The origin probe reads the author's records as live, so they are adopted.
  4. `FromOrigin` is false, so an adopted record keeps `Review` false.
  5. `SpawnPush` and every later push treat it as an ordinary pair.
- The change description says a review cannot be adopted by another machine, but nothing I read refuses it.
- Evidence: `readopt.go:81-87` and `:202`; `internal/fabriccore/pairbranch.go` `PairBranchVerdict`; `internal/fabricengine/add.go:311-318`; `internal/fabricengine/remoteleftover.go` `probeWeftLeftover`.

F2. BLOCKING, design. `internal/fabricengine/pushanchored.go:237-241`, `internal/runpusher/start.go:158-160`.
- Summary: a review pair whose origin record is not written yet reads as ordinary and can be pushed.
- Race: the mark is read before `acquireTeardownShared`. `Add` holds that lock exclusively and writes the record last. A push started during the add reads false, waits for the lock, then pushes both sides with the stale answer. It creates `<author's branch>-weft` on origin or collides with the author's own.
- Crash: an add killed between the records fork and the record write leaves a standing worktree with no mark. `startRunPushers` then starts a pusher on resume, because only the mark is asked. `pairteardown.IsReview` falls back to the board entry; the push paths do not.
- Fix direction: read the mark under the teardown lock, and treat a pair with no origin record as not pushable.
- Evidence: `pushanchored.go:237-241` against the later lock; `fabriccore/add.go` `addActions` (record write after `wired`); `teardownpush.go:19-35`.

F3. MEDIUM, design. `internal/fabricengine/originreconcile.go:328-337` and `pushanchored.go:237-241`.
- Summary: the new mark read turns one damaged ordinary pair into a failure of the whole hub reconcile, and of that pair's own push.
- Case: an ordinary pair has its origin record but no `.weft` lock directory. `ReadOriginFor` returns an error.
- `originTargets` now calls it for every pair in scope and returns the error, so a hub-scope `ReconcileOrigin` fails for all pairs. Before, only the run's own record was read, for the parent branch.
- `PushPairAnchored` now errors before the `ensureWeftLockDirAt` call that would have restored the directory.
- Evidence: `internal/fabricengine/origin.go:52-80`; `originreconcile.go:328-337`; `pushanchored.go`, the `ensureWeftLockDirAt` call after the lock.

F4. MEDIUM, design. `internal/reviewtask/file.go:66-96`.
- Summary: `lym review --profile <unknown>` files and releases the task instead of refusing.
- `File` writes through `Board.UpsertTask`, which skips `prepareEntrySettings`, where `lym board upsert` looks the profile up. The task starts, its pair is made, and Seed-Child then stops on `ErrInvalidRunSettings`.
- This contradicts the doc comment that every refusal comes before the first write. `TestFile` itself files with profile `careful`, which the shipped template does not hold.
- Evidence: `internal/boardcli/runsettings.go:67-75`; `internal/battencli/runsettings.go:96-99`; `file_integration_test.go`, first row.

F5. BLOCKING, design. `internal/pairteardown/removal.go:32-47`, used at `internal/battencli/cleanup.go:179` and `cancelcmd.go:213`.
- Summary: once both the pair and its board entry are gone, `IsReview` reads false, and the discard then deletes the author's branch on origin.
- Case: a finished review of `login` while origin still holds the branch.
  1. The operator runs `lym fabric remove login`, the way the verb's help names.
  2. `settleClaim` marks the entry done, since batten's state is done.
  3. Another run's Land prunes done entries before the dobby's `ClearDoneRun` tick.
  4. `IsReview` finds no record and no entry and returns false.
  5. `TaskBranchOnOrigin("login")` is true, so `DiscardTaskBranch` archives and deletes it.
- `lym batten cancel <slug> --remove` after the entry is removed takes the same path.
- It needs that ordering, but the result is another author's branch deleted. Nothing durable, such as batten's run record, marks the run as a review.
- Evidence: `removal.go:37-46`; `cleanup.go:178-197`; `claim.go` `settleClaim`; `internal/battencli/land.go:153-161`; `internal/dobbyengine/donerun.go`.

F6. MEDIUM, design. `internal/samplerengine/config.go:49`, `contracts/recipes/sampler-recipe.yaml:254,269,283`.
- Summary: `sampler.land: false` on a sampler task that is no review ends the run unlanded, then tears it down as landed.
- The key is open to the hub file, profiles and `run_settings`. With Describe, PR-Review and Finalize skipped, the child is done. Land reads "landed nothing". Worktree-Teardown still sends `Landed: true, Remote: true`.
- The entry is marked done and the pair is removed with its origin steps, although the work never reached the parent. I did not trace whether the branch gate would keep an unmerged code branch.
- Fix direction: refuse the key off a review, or derive the gate from the review itself.
- Evidence: `internal/battencli/wire.go:422-436`; `internal/battenshed/land.go:220-231`.

F7. LOW, design. `internal/battencli/teardownpush.go:88-91`.
- Summary: a brief origin or GitHub failure halts a finished review's batten run.
- `level` now makes a network read. Its error makes Worktree-Teardown Stuck with "resume with `lym batten run`". Returning not-level would end the row Done and leave the pair to the dobby, which retries.
- Evidence: `internal/battenshed/teardown.go` `pairIsLevel`.

F8. LOW, design. `internal/reviewtask/file.go:73-78`.
- Summary: a branch whose whole name is digits cannot be reviewed.
- `strconv.Atoi` takes `2024` as a pull request number. The refusal for a missing pull request, or the wrong pull request, names no way to mean the branch.

F9. LOW, design. `internal/dobbyengine/starts.go:590-594` with `:258-260`.
- Summary: a review takes a slot on later ticks while its first pass has left no listed run.
- `startReady` skips `running++` for a review, but `runsInFlight` counts every unlisted first-pass flight. The `flight` record carries no review flag, so the queue can be held by one slot for that window.

F10. LOW, design. `internal/fabricengine/reviewpair.go:64`.
- Summary: the default-branch fetch is refused when origin rewound that branch, so the perch diffs against a stale base.
- The refspec has no leading `+`, while `fetchMovedHeads` forces the same kind of ref. The caller only logs a warning.

F11. LOW, design. `internal/loomshed/samplersession.go:397`, `internal/loomcli/samplerwiring.go:85-92`.
- Summary: the subject read runs inside the wake and ignores the context for its git half, so a slow origin delays the done flag and the pause.
- `CodeBranchOnOrigin` takes no context. `PATTERN-pair-remote` says git calls to a failing host wait machine-wide, for two to thirty minutes. During that wait the row reads neither the done flag nor a new pause.

**Outside my lens**
- `internal/dobbyengine/view.go:225-240` still shows a waiting review as held by the caps and counts it against the slots.

**Tool calls**
1. Read `snapshotorigin.go`, `runread.go`, `claim.go` and the `runfsm` code-tip uses: the context lacked the code-tip rule and `settleClaim`.
2. Read `remoteleftover.go`, the body of `PushPairAnchored`, `fabriccore/pairbranch.go` and `NamedWorktree`: the context lacked the lock order in the push and the origin branch lookup by slug.

I created no throwaway repository.
