```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I traced everything that calls, reads or asserts it and checked whether the diff leaves any of it wrong.

**Affected set per change**

- **`loadGate` signature and plain-worktree branch (#379).**
  - Callers: `run.go` `runTest` is covered. `cardfixer.go:168` is covered: it gained the extra blank, and it only runs after `resolveHub` says the dir is in a hub.
  - The gate package doc (`internal/gatecli/doc.go:365-367`) is covered.
  - Integration test `TestGateTest_UnsetDirFollowsTheAnchor` is covered.
  - `fileLengthRatchet` entry for `run.go` removed: covered.
  - Other gate verbs that use `resolveHub` and fall back to `lymcwd.ResolveWorktree` (`cardverify.go:84`, `report.go:83`, `status.go:54`, `redfirst.go:149`, `farm.go:92`, `pair.go:154`) still treat a plain worktree as being in no hub. The issue asks only for `gate test`, so I did not flag these.
  - The detached front `frontDecision` (`detachfront.go:286-311`) is **not covered**. It is reached by every `gate test` call that has a strand name and no `--wait`, which is the subagent case from issue #379. See finding 1.
  - The refusal in `gateslot/config.go:376` is no longer reached for a plain worktree of a hub. Nothing is left wrong.
  - `docs/overview.md:1046-1057` describes `gate test` without naming the outside-hub case either before or after this change. Nothing stale.
- **`lymcwd.MainWorktreeRoot` (new).**
  - Its only caller is `hubOfRepository`.
  - `lymcwd` already imports `dotgit`, which `PATTERN-cwd-resolution` allows. Covered.
- **`Reader.FilesUnderDirAtRevision` (#380).**
  - Implementers: `*gitrepo.Repo` (`gitrepo/blobread.go:202`, with an existing integration test) and `fakeRepo` (`fake_test.go:171`). Covered.
  - `Repo` was already reading this method from a `gitrepo` caller (`fabricengine/snapshotrecords.go:61`). `cmd/lym/gitrepoboundary_test.go` pins neither the old directory reads nor this one, so the boundary test needs no change.
  - `FilesInDirAtRevision` and `SubdirsAtRevision` still have many other `reportengine` callers (`rounds.go`, `wakes.go`, `stops.go`, `fixers.go`, `cost.go`, `raddle.go`), so leaving them in the interface is correct.
- **`Options.joinOnly` / `judgeFreshness`.**
  - The only reader of `Landing.Fresh` is `weeks.go:263`, which runs on the `Compute` path and is not reached with `joinOnly`.
  - `ListLanded` reads only `Tag`, `Commit` and `Committed`.
  - The `reportengine/doc.go` update is covered.
- **Drift judge guard (#382): `judgeAskCopies` and `judgeSnapshotAsksCopy` removed, `keptAsksDir` added.**
  - No reference to the removed symbols remains anywhere in the repository.
  - The `driftengine/doc.go` guard section is updated.
  - No doc, stencil or `pattern/` file describes the old exemption; a grep of `docs` and `internal` `*.md` found none.
  - `burlerengine/parentreview.go` (`keepParentAsks`, `seedParentAsks`) is the writer and reader of the kept directory. It is unchanged and agrees with the new doc text.
  - Covered.
- **`resumeJudgeSession` restamp and the reorder in `runJudgeSession`.**
  - `driftengine/doc.go:266-272` is updated.
  - The readers of `CheckedAt`, `GuardHalt` and `EndedAt` (`changeTime`, `changedSince`, `recordGuardHalt`) take the mark as it is on disk. They need no edit for the new write.
  - The new `verify_test` case is present.
  - Covered.
- **`hubreconcile` `ownWrites` restore (#378).**
  - Both commit-failure sites use the filtered restore.
  - `hubreconcile/doc.go` is updated.
  - The new integration test is present.
  - The failure sites before the commit still restore the full `prior`, which is unchanged behaviour.
  - No other doc describes the restore.
  - Covered.
- **Commit messages and departures.**
  - Each of the four fix commits carries a `Root-Cause:` trailer.
  - No commit carries a `Pattern-Departure:` trailer, and none is needed.
  - The six `Loosened-Check:` trailers on 35dd28422 name the removed `TestJudgeSnapshot` rows. The three removed rows that were missing from the trailers (`JudgeAskAnsweredBesideAnEarlierReviewAskIsNoChange`, `SnapshotWithoutAnAskCopyReadsTheRecordAtItsHead`, `ReviewAskReportMovedBesideAJudgeAskIsNoChange`) all asserted no change (`nil`), so dropping them loosens nothing.
- **Declared PATTERN changes.** The directive declares none, so there is nothing to land.

**Findings**

1. **MEDIUM — design — `internal/gatecli/detachfront.go:286-311` (`frontDecision`).**
   The detached front was not updated for the plain-worktree case, so for a strand-run call in a plain worktree of a hub it resolves to the plain worktree instead of the hub:
   - It sets `inHub=false` and `pool=nil`.
   - It sets `recordsDir` to `runLogDirOf(plainLocation, false)`, which is the plain worktree's wait dir.
   - It calls the keep-warm resolver with `fabricengine.ConfigDirs(plainLocation)`.

   Meanwhile the detached runner's `runTest`, through the new `loadGate`, takes the hub's slots and writes its run records to the hub's run-log dir (`report.go:157-161`, `inHub=true`). The consequences:
   - `chooseCap` (`detachfront.go:482`) reads a directory the run never writes, so it never picks the long cap.
   - The front's "run going" answers carry no pool (`detachfront.go:646`, `787`), even though the call waits on hub slots.

   This is the subagent path issue #379 reports. Evidence: `detachfront.go:286-311`, `:482`, `:646`; `gateload.go:45-54`; `report.go:157-161`.

2. **LOW — consistency — `internal/gatecli/detachfront.go:961-965` (`registerRunner`).**
   The doc says "a worktree outside every hub ha[s] no pair, and register[s] nothing". That still holds, but with this change a runner that is not registered can hold the hub's gate slots: the front skips `runproc` registration while the child runs slotted as a hub call. Nothing ends that runner through `runproc` if it is orphaned. The doc comment and the new behaviour of the plain-worktree call do not match. Evidence: `detachfront.go:961-973`; `run.go` `if inHub { exe.pool = hubgeom.GateSlots(location) ... }`.

I created no throwaway repositories.

Tool calls:
1. Grepped for leftover drift symbols, docs mentioning the changed behaviours, the `gitrepo` boundary test and `Reader` implementers: the manifest did not cover docs or the boundary test.
2. Listed the repository root, the `SubdirsAtRevision`/`FilesUnderDirAtRevision` implementers, the remaining `reportengine` uses of the directory reads, and `.md` files naming the gate or judge guard: to settle whether the interface and prose are complete.
3. Grepped `docs/overview.md`, the detached front's `recordsDir`/`pool`/`inHub` uses, and gate-config refusal prose: the manifest held `frontDecision` but not where its fields are used.
4. Read `detachfront.go` `chooseCap` (470-500) and `registerRunner` (955-980): needed to judge what the plain-worktree front's wrong `recordsDir` and `inHub` do.
5. Grepped `docs`/`internal` `*.md` for judge-guard and kept-ask prose and for `report landed` docs: to confirm no other doc describes the changed behaviours.
