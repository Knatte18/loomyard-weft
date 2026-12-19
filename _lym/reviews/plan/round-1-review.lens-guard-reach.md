```yaml
lens: guard-reach
outcome: reported
```

Task: guard-reach lens. For each guard, refusal or branch the cards add or move, check whether real state can reach it and whether the guarded site recurs unguarded.

**Per guard, reachable or not**

- **Card 2:**
  - `ReconcileStop`'s branches (nil seam, unreachable, ended, stopped, re-entry), `ParentSync`'s stuck reasons and `FastForwardPair` refusals, `ConfigChangeNotice`'s could-not-be-read text, and `LandHalt`: reachable. Each is an existing branch that moves.
  - `Stop`'s halt-kind mapping: reachable. `landingHalt`'s empty kind already halts with none (`stuck.go`).
- **Card 3:** `JoinChoice` "no entry with no queue" is reachable; card 8's flow takes it with `Queue` nil. The gather, lead, bisection and prefix branches are reachable only through `MemberDeps` and the queue, so no flow reaches them. The card says so, and that is no finding under this lens.
- **Cards 4–7:** `FixReviewAcceptance`'s `ErrNoFixReviewHalt` refusal, `LockRecheck`, `LockWait`, `NextPreMergeStep` and `handedOverStop`'s skip: reachable. Each is an existing branch that moves; none is a new guard.
- **Card 8, the nil-seam claims:** held. Every seam the flow leaves nil is nil-guarded on the local-landing path:
  - `ChangedPaths`: `finalize.go:1513`, `finalize_record.go:44`, `finalize_narrowing.go:41`.
  - `RecordsHead`: only reached under the queue (`finalize_queue.go:103`) or for batch members (`finalize_batch.go:924`).
  - `CommitParentRecords`, `MarkTaskDone`, `ApplyLocalPattern`, `RecordLanding`, `DetachState`, `RemoveLeftovers`, `ConfigChanges`, `Notify`, `LandBlockers`, `IndexRowBase`, `FindLanding`, `MergesClean`, `NewestLanding` and `ParentAheadByOwed`: each guarded at its call site.
  - `LineChange` is reached only past `rec.Baseline == ""` (`finalize.go:1264`).
  - The card's reason for filling `TaskHead` points at the wrong sites (finding 2).
- **Card 11:**
  - `HostRoutes` plus the `installedRoutes` refusal: reachable, by a tented process with no installed routes. It matches today's `ownRecordsRoute` and `tentBoardRoute` (`tentrecords.go:69-147`). The pull routes `pullOwnRecordsOnHost` and `tentBoard.pull` share the two edited route functions, so the site does not recur unguarded.
  - `HostOwnBranchRefusal`: reachable. The prime case is a hard error and a `PairOwnBranch` error becomes the refusal text (`hostgitrequest.go:175-193`).
  - The claimed empty-path early return in `commitBoardPaths` does not hold today (finding 1).
- **Card 13:**
  - `RemoveOriginUnreachable`: reachable, through a prime or records repository with no `origin` remote (`remove.go:250-257`). The other-error refusal is reachable through the `RecordsRepoRoot` and `RemoteURL` errors.
  - `RemoveRequest`'s ended and owned-elsewhere local request, the dropped `--remote`, and the gone-pair settle: reachable (`remove.go:96-123`).
  - `AnchorOwnerRefusal`'s standing-move-record exemption: reachable in production, because a move interrupted after `deps.Begin` leaves the record (`anchor.go:388-447`). So it is a live guard. Whether a test reaches it is outside this lens.
- **Card 15 and card 16, claims:**
  - No claim refusal exists. `settleBoardClaim` only warns and returns (`claim.go:70-120`); the refusals in `skip.go` are `ErrRunRunning` and `ErrDriverBusy`. Card 16's "a claim refuses nothing" holds.
  - The claim-done skip in `driverChecksSkipped` is reachable through a done board entry (`skip.go:51-53`).
  - The busy refusals are reachable: run lock held by a live process gives `runLockRefusal` (`skip.go:263-291`); a held driver lock gives `driverLockBusyError`.
- **Card 17:** `recordsPush` (nothing to record) is reachable, through a push to a URL or path, or an unmapped branch (`pushdestination.go:114-117`). `chooseTrackingRefMove`'s switch is reachable in both versions. At `7fb00112a` the in-process write comes after the switch (`git show 7fb00112a:internal/gitrepo/pushdestination.go`, the `moveTrackingRef` body).
- **Cards 10 and 12:** the ownership reasons, `RescueChoice` (lock not taken defers) and `ArchiveTagChoice`'s refuse are existing branches that move, all reachable.

**Findings**

1. MEDIUM · consistency · `_lym/plan/11-fabriccore-host-git-rules.md`, Intent, `commitweftpaths.go` and `tentrecords.go` bullet.
   - Summary: "`commitRecordsPathsHeld` and `commitBoardPaths` … a skipped git or empty path list still returns first" is false for both today.
   - `commitRecordsPathsHeld` makes neither check; they live in its caller `commitRecordsPaths` (`commitweftpaths.go:26-31`, doc at `commitweftpaths.go:46-47`).
   - `commitBoardPaths` runs the local `repo.StageAndCommit` before its empty-paths check, which guards only the host route (`tentrecords.go:150-160`).
   - Built as written, it adds an empty-path return ahead of the local commit. That changes the local path, against the card's "unchanged … words" and the overview's no-verb-change decision.
   - Fix: state the guards where they stand. The local `StageAndCommit` in `commitBoardPaths` runs before the empty-paths check and stays there; `commitRecordsPathsHeld` relies on its caller.
2. LOW · consistency · `_lym/plan/08-landingshed-rig-flow.md`, Intent, `TaskHead` bullet.
   - Summary: the cited unguarded `TaskHead` calls (`finalize.go:1182`, `finalize.go:1426`) are not where the flow reaches it.
   - `finalize.go:1182` is reached only past `rec.Judged != ""` and a found, non-up-to-date merge record matching it (`finalize.go:1172-1181`); with no fixer it is never reached.
   - `finalize.go:1426` is reached only on a merge that is not up to date.
   - The flow's first unguarded calls are `mergeUnlocked` (`finalize.go:453`) and `parentMergeTip`'s caller in `parentmerge.go:34`.
   - The conclusion, that `TaskHead` must be filled, stands; the stated grounds point at sites the flow may never hit.
   - Fix: cite `finalize.go:453` and `parentmerge.go:34`.

Throwaway repositories created: none.

Tool calls:
1. `commitweftpaths.go` 25–66 and `tentrecords.go` 56–160: the routing guards card 11 moves, not in the manifest.
2. `remove.go` 63–146 and 245–290: `reconcileForRemove` and `remover.run` branches for card 13, not in the manifest.
3. grep of `ChangedPaths`/`RecordsHead`/`TaskHead` and `hostgitrequest.go` 175–196: card 8's nil-guard claims and card 11's own-branch refusal.
4. `anchor.go` 388–470 and the claim/skip error constructors: reachability of the move-record guard (cards 13/14) and of claim refusals (card 16).
5. grep of the other seams' nil guards: whether the nil seams on card 8's flow path are guarded.
6. `finalize.go` 1263–1284 and `parentmerge.go` 60–90: the `LineChange` and `ParentAheadByOwed` guards on card 8's path.
