```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed.

**Findings**

1. **MEDIUM**: `internal/fabriccli/requiredseams_integration_test.go`, the new reserved-run status write (F11). In a full-package run, the test passes with `Reserved` broken.
   - It relies on `ReconcileOrigin` failing with `ErrReplayerMissing`.
   - `boardkit.InstallReplay` registers once per process and is never restored (`internal/testkit/boardkit`, `InstallReplay`).
   - `TestCommand_RemoveRefusesWhileALandingStands` (`removelanding_integration_test.go:55-57`) calls it. That test is serial, and its file sorts before `requiredseams_integration_test.go`, so the replayer is already registered when `TestInstallRequiredSeams` runs.
   - With a replayer present, a `self` run read as a run causes no error. `report.Entries` comes from pairs, so nothing else shows it.
   - The parent's mutation check used `-run`, which skipped the registering test.
   - The new comment "which this binary registers no reader of" is false.
   - A fix needs an observation that does not depend on registration. One option, which I did not run, is a `self` status the codec cannot decode: `runRecorded` would then error only if `self` were not reserved.

2. **LOW**: `internal/pairteardown/runread.go`, `childOnOrigin` parse error (F9). The printed path is not the record's tree path in an anchored hub.
   - `originStatusBytesAtTip` reads `path.Join(anchor, statusRel)`, while the new message prints `statusRel` from `shedrun.TreeRunFileRels` without the anchor.
   - The comment "The read above built this same path from the slug" is therefore false there.

Nothing else found. The tracked Go files hold no stale references to the removed fields, exports or old signatures.

Tool calls:
- `git grep` for removed symbols and build-tagged files: my context did not show repo-wide references after the edits.
- `grep` of `InstallReplay`, `RegisterBoltReplayer` and the fabriccli callers: my context did not show whether the registration persists across tests.
