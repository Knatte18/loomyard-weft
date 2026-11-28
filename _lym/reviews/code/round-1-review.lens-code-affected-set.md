```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what the diff's changes force outside the lines it touches.

**Per change, the affected set found:**

- **`pairteardown.HandOverOwnedElsewhere` gains a `RunPush` parameter.**
  - Production callers are `internal/battencli/catchup.go:149`, `internal/beamcli/dobbydeps.go:250` and `internal/loomcli/pusher.go:177,196`. All are updated and pass `RunPush{}`, so the nil sleep and installed notifier behave as before. Covered.
  - The only test caller is `handover_integration_test.go`, which is updated. Covered.
  - Package doc `internal/pairteardown/doc.go:191-193` describes the behaviour, not the signature, and is still accurate. Covered.
  - The function's own doc line about `BackoffSleep` and `Notifier` is not borne out (finding 1).
- **`pairteardown.pushOwedRunCommits` takes `RunPush`.** Its one caller is `HandOverOwnedElsewhere`. Covered.
- **`RunPush.Notifier`, read by `PushRun` (into `SyncOptions.Notifier`), `HandOver` (into `HandOverRequest.Notifier`) and the takeover pass.**
  - `SyncOptions.notifier()` (`failedpush.go:47`) is read by `recordPushFailure` at `pushclassified.go:615` and `pushanchored.go:444,515`. The nil fallback is unchanged. Covered.
  - `RunPush` literals elsewhere leave the field nil, so they keep the installed notifier. Covered.
- **`fabricengine.HandOverRequest.Notifier` and the `HandOverTips` doc and fallback.**
  - Literals at `fabricengine/handover_integration_test.go:56,247,267` and `codetipsettle_integration_test.go:147` leave it nil, so the installed notifier is used.
  - The row `ADroppedPauseIntentPostsOneNoticeNamingTheMachineAndTheIntent` at `handover_integration_test.go:277` still installs the notifier, so it pins the nil fallback.
  - `fabricengine/doc.go:174` names `HandOverTips` with no notifier claim. Covered.
  - `orchcli/pushnotifier.go:23-36` installs the process notifier, and production hand-overs still reach it through the nil fallback. Covered.
- **`boardengine.Config.BackoffSleep` (`yaml:"-"`) and `Board.backoffSleep` into `SetStatusPushed`.**
  - `ApplySkipEnv` (`skipenv.go:13`) copies the whole struct, so the field survives.
  - The yaml tag keeps the field out of config loading, so no `configengine` key or `PATTERN-config-key-names` wording is affected.
  - Other `New(cfg)` sites leave it nil, which is a real sleep as before. Covered.
- **`boardengine.OwnerRequest.BackoffSleep` into `SetOwners`.**
  - Production literals in `hubgeom/dobbygeom.go:127`, `beamcli/create.go:174,196`, `orchcli/ownerpause.go:118`, `battencli/owner.go:210,229`, `boardengine/holdwrite.go:313` and `machinecli/set.go:256` leave it nil, so they behave as before.
  - `holdwrite.go:313` rebuilds an `OwnerRequest` without copying `Sleep` either, so it is consistent and not a finding. Covered.
- **Removed `captureNotices` helper and removed "not parallel" comments.**
  - `PATTERN-test-speed` "Tests run in parallel" needs a comment only on non-parallel tests. The two tests are now parallel and drop the comment.
  - No other `InstallPushNotifier` call remains in `internal/pairteardown` tests, so no parallel row can see a notifier another test installed. Covered.
- **PATTERN entries.**
  - `PATTERN-test-speed` "Time is injectable": the new seams are struct fields, not package vars. Compliant.
  - `PATTERN-pair-remote` and `PATTERN-run-fsm` (`pattern/PATTERN-run-fsm.md:63-65`) make no notifier or backoff claim the diff contradicts. Covered.
  - No PATTERN changes are declared, so nothing has to land.
- **Commit messages.** Neither commit carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed: the task fixes no bug, and the diff loosens no assertion. Covered.

**Findings:**

1. **MEDIUM, consistency.** Location: `internal/pairteardown/handover.go:303`, the `HandOverOwnedElsewhere` doc comment.
   - It says that of `push` "it reads only BackoffSleep and Notifier, which serve every push and notice of the hand-over". `BackoffSleep` does not serve the hand-over's own pushes.
   - `HandOver` forwards only `push.Notifier` into `fabricengine.HandOverRequest` (`pairteardown/handover.go`, the request literal in `HandOver`), and `HandOverRequest` has no sleep field.
   - The owner archive tag pushes call `pushArchiveTag(rec, dir, tag, nil)` (`internal/fabricengine/ownerarchive.go`, `archiveOwnerTip`).
   - That reaches `gitrepo.PushWithRetryReasons` with a nil sleep (`internal/fabricengine/archive.go:259`). A nil sleep falls back to a real `time.Sleep` (`internal/gitrepo/pushretry.go:124`).
   - So `BackoffSleep` reaches only the `PushRun` pushes of the owed commits, not the archive tag pushes of the hand-over.
   - The doc should name the owed-commit pushes only, or the sleep should be threaded through.

Tool calls:
1. Grepped Go and markdown for "installed push notifier", "InstallPushNotifier" and "hand-over notice", to find docs and comments describing the changed notifier behaviour, which the manifest did not cover.
2. Grepped `fabricengine/doc.go`, `PATTERN-pair-remote.md` and `PATTERN-run-fsm.md` for hand-over and notifier wording, and searched for production `OwnerRequest{` literals, to check rule docs and the other constructors of the changed struct.
