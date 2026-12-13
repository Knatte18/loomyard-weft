# Relevant files

- `internal/fabricengine/housekeeping.go` `housekeepStores`, `compactStore`, `dropExpiredArchiveTags` — the local expiry D5 extends and the home of D3's verb
- `internal/fabriccore/housekeeping.go` `ExpiredArchiveTags`, `DroppableArchiveTags`, `ArchiveTagCopy` — the date cut and local drop rule D3 and D5 extend
- `internal/dobbyengine/boltsquash.go` `squashBoard`, `finishBoltSquash`, `boltSquashDue`, `BoltSquashState` — the daily job D2 mirrors
- `internal/fabricengine/cleanupremotewarp.go` `CleanupRemoteWarp`, `remoteTagRefs`, `remoteBranchTips` — origin tag and branch listing through the namespace, and a pusher of tags origin lacks
- `internal/fabricengine/pendingteardown.go` `pendingTeardownPath`, `writePendingTeardown`, `clearPendingTeardown` — the record D5 keeps a slug's tags for
- `internal/fabricengine/config.go` `ArchiveTagRetentionKey`, `ArchiveTagRetention`, `BoltSquashKey` — where D1's key and its category go
- `internal/fabricengine/template.yaml` — the shipped default and comment of D1's key
- `cmd/lym/destructiveguard_test.go` `destructiveGuardBannedTokens`, `destructiveGuardAllowlist` — D4's banned token and allowlist entry
- `internal/gitrepo/push.go` `PushTag`, `DeleteRemoteBranchLeased` — the leased remote delete D4's tag operation follows
- `internal/reportengine/doc.go` — states which archive tags reports read; gets the expiry's report limit
- `internal/hubevents/event.go` `KindBoltSquash` — where D2's event kind joins
