```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change the diff makes, I looked for everything outside its lines that calls, reads, asserts or describes it, and checked whether it was left wrong.

**List: per change, the set found, covered or not**

1. **`Deps.RecordsCommitsSince` and `Deps.RecordsFileAt`, now required by `JudgeSnapshot.Changes`.**
   - Production wiring: `loomcli/driftwiring.go` `driftDeps` sets both. `shedrecipe/entries_drift.go:36` `driftDepsFrom` copies `env.Drift` whole, so both reach the guard. Covered.
   - Test fixtures: `verify_test.go:243-244` and the `judgesnapshot_test.go` fixture set both. Covered.
   - Up-front seam checks: `DriftVerify.Call` (`verify.go:84-100`) and the shedrecipe row constructor (`entries_drift.go:176-192`) list `RecordsChangedSince` but neither new seam. **Not covered** (finding 1).
   - `driftcli` `checkDeps`: the amend path never calls `Changes`, so it does not need them. Covered.
2. **`Deps.JudgeSnapshotDir` through the new `driftengine.JudgeSnapshotDir`.**
   - loom wiring passes `seedSlug(WorktreeName)`; drift wiring passes `w.location.WorktreeName`.
   - `seedSlug` is the identity (`loomcli/seedinput.go:77-79`), so both name the same directory. Covered.
   - Lock path `judgeSnapshotLock` derives from the directory and is unchanged. Covered.
3. **`AmendRequest.Accept`, `Amendment.Accepted`, kind `accept`, `amendForms`, and the `amend` help and doc.**
   - `driftcli/amend.go` help, flag and request, and `driftcli/doc.go`: updated.
   - `driftengine/doc.go` Amend paragraph and `records.go` Kind doc: updated.
   - Stencils that mention `lym drift amend` (`autonomy-kind-run-notice.md:26`, `webster-body-verify-fix.md:18`) and `darn-recipe.yaml:147` describe the expectation amend only; none lists the forms, so none is made wrong.
   - The `scope.json` field is additive (`omitempty`), which fits `PATTERN-tolerant-records`. Covered.
4. **Guard halt message: the new `--accept` way forward, and "restored or accepted since the last check".**
   - Assertions in `verify_test.go` and `amend_test.go` are updated.
   - The only other occurrence is `verify.go:699`'s doc line "what was restored since the last check". It is still true, so not a defect.
   - No stencil, doc or spec outside `driftengine` quotes the halt text (repo grep). Covered.
5. **`changeTime` replaced by `judgeChange`/`judgeChanges`, which now drop changes instead of wording them.**
   - Callers: `changedSince` only. Covered.
   - Package doc in `driftengine/doc.go` and the `changedSince` doc: updated.
   - `SessionMark`'s `CheckedAt`/`EndedAt` and `GuardHalt.At` field docs still describe the window and agree. Covered.
6. **`hubreconcile.WorktreeCommitSubjectPrefix`.**
   - The one writer (`walk.go:501`) and the one reader (`driftwiring.go:344`) share the constant, with no other literal of the subject in `internal/` or `cmd/`. This fits `PATTERN-code-conventions`. Covered.
7. **`fabricengine.RecordsCommitsSince` and `RecordsFileAt`.**
   - They use the typed `gitrepo` methods `CommitsNotIn` (pinned in `cmd/lym/gitrepoboundary_test.go:52`), `CommitDetail` and `FileAtRevision`, which `fabricengine` already calls elsewhere (`beamline.go:73`, `integrateweft.go:129`, `committedfile.go`).
   - The pin test lists only methods that call a runner directly, so it needs no change. Fits `PATTERN-gitrepo-client-boundary`. Covered.
8. **`ReopenJudgeWindow`, called from the goto hook.**
   - The hook `gotoAdmitted` is reached from `arm.go:533` and `arbiterconsume.go:37`, and both get the new step through it.
   - `gotoresume_test.go` drives the hook only with target `Darn-Write`, which never reaches the new step, so it still passes. Covered.
9. **`ScopeRecord.SnapshotLost`, now also set by a goto.**
   - Readers at `verify.go:173`, `:604` and `:883` treat it as before: take a new snapshot. Covered.
10. **File-length ratchet.** `verify.go` has 1374 lines and its entry is lowered to 1374. Covered.
11. **Commit messages and departures.** No `Pattern-Departure:` trailers appear in the range, and no PATTERN changes are declared. Nothing to check.

**Findings**

1. **LOW · consistency · `internal/driftengine/verify.go:84-100` (and `internal/shedrecipe/entries_drift.go:176-192`)**
   - Summary: the up-front seam checks of `DriftVerify.Call` and of the Drift-Verify row constructor were not extended with `RecordsCommitsSince` and `RecordsFileAt`, which `JudgeSnapshot.Changes` now requires (`judgesnapshot.go` `Changes`' `requireSeams`).
   - Effect: a wiring that lacks either seam passes construction and fails only at the first guard check, mid-run. Today's wiring is unaffected, since `driftDepsFrom` copies `env.Drift` whole (`entries_drift.go:36-41`).
   - Evidence: `verify.go:95` lists `RecordsChangedSince` only; `entries_drift.go:187` lists `Drift.RecordsChangedSince` only.
   - Fix: add both seams to both lists.

No other member of any affected set is left wrong. I created no throwaway repository.

Tool calls:
1. Repo-wide grep for the halt wording, the amend forms and the new seam names, plus the boundary pin test: to find docs, constructors and pins outside the manifest.
2. Read `verify.go:80-115`, `shedrecipe/entries_drift.go:165-215` and the pin-test header with `fabricengine`'s `CommitDetail`/`FileAtRevision` callers: the seam lists and pins were outside the manifest.
3. Read `shedrecipe` `driftDepsFrom` and the loom `env.Drift` assignment: to settle whether the new seams reach the guard at runtime.
4. Read `seedSlug` and `driftcli`'s location resolution: to check that both wirings name the same snapshot directory.
5. Read the `PATTERN-sole-parsers.md` format list and `judgeSnapshotLock`: to check whether the commit-subject match and the lock path fall under a sole-parser or lock rule.
