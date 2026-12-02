```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency lens over the round's change set, checking that siblings and twins of the changed text still agree.

1. **MEDIUM — `internal/fabricengine/doc.go:759`.** The package doc says each broad test drives the exported API "with the lock-wait hook as its one test seam". The fix adds a second seam: `SetTakeoverBeforePushHookForTest` in `export_test.go` installs `takeoverBeforePushHook`, and `TestTakeOverRun_LandsTheEntryOnATipPushedWhileItsPushWasRejected` uses it. The fix reworded the sentence just above it (F8) but left this one.

2. **LOW — `internal/fabricengine/export_test.go:1-2`.** The file header lists what the file exposes: "the lock-wait hook, lock paths, the merge record, the hook sentinel and the run-records seam's paths". The new takeover push-hook setter is not in that list.

3. **LOW — `_lym/landing/summary.md`, "Config reads" section.** It says `LocalConfig` reads "with no git process". The fix (F5) makes `LocalConfig` fall back to `r.Config(key)`, which runs git, when go-git cannot open the repository. The summary's "In-process refs" bullet describes the `files`-versus-other split for branch and ref reads but not this fallback. The `LocalConfig` doc comment in `internal/gitrepo/remote.go` states it; the summary does not.

4. **LOW — `internal/fabricengine/doc.go:755-757`.** The test-layout paragraph lists the broad families as pair verbs, sync verbs, reconcile and clone, merge and takeover. The new discard subtest sits under `TestRemove_ArchivesTheRecordsTipAndTearsThePairDown` and the new takeover test is a separate non-parallel function. Both fit the families, so this holds. The paragraph does not mention that one test file runs a non-parallel test because of a process-global hook, which is only a note.

Twins I checked that still agree:
- `readBranch` and `readBranchFrom` share their body through delegation.
- The `snapshotReader` signature changes were applied in `add.go`, `checkout.go`, `remove.go`, `reconcile.go` and `remoteteardown.go`.
- `localBranchTip` stays for `ownerarchive.go` and `handover.go`, which no reader reaches.

No further tool calls made.
