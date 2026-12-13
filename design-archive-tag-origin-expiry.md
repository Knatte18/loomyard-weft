# Expire the records store's archive tags on origin past a hub-wide retention, daily from the prime dobby

`archive-tag-origin-expiry` · Task · feature, fabric, git, dobby, report, pattern · running · Code-Burler-Review

Decision record: [Sketch](decision-archive-tag-origin-expiry.md)

Filed from the Sketch `weft-archive-tag-expiry`.

Takes: the Sketch's decision record whole; gitrepo's push round (internal/gitrepo/pushround.go: roundRequest, pushInRound, runPushRound, pushBatch, pushRequests), its leased ops DeleteRemoteBranchLeased and UpdateRemoteBranchLeased with ErrLeaseRejected, and RefNamespace; fabricengine's dropExpiredArchiveTags in housekeeping.go, remoteTagsUnder (remoteleftover.go), RecordsArchiveTags (snapshotrecords.go), pendingTeardowns (pendingteardown.go), countCommitsOriginLacks and tagsOriginLacksByTree (clone.go), ConfigSpec's Categories and ArchiveTagRetention in config.go, and the two-layout flow of broadsquash_test.go (newBroadHub and hubforge.NewOneRepoHub); fabriccore's ExpiredArchiveTags and DroppableArchiveTags; dobbyengine's board squash job (boltsquash.go, its State field in state.go, its loop.go hooks, TestSquashBoardDaily) and its wiring in beamcli's hubBoltSquash (dobbyprime.go) and dobbydeps.go; hubevents' Kind constants in event.go and importance.go; cmd/lym/destructiveguard_test.go's banned tokens, whole-file allowlist and the early return of TestNoDestructiveBypass_FabricengineProductionSource. Bounds the writer must keep: internal/dobbyengine/loop.go stands 7 lines under the 1000-line cap, so the job's loop state and wait go in its own file behind a helper; internal/beamcli/dobbydeps.go is on the file-length ratchet and must not grow, so the wiring's bulk goes in dobbyprime.go
Delivers: D1: fabric.origin_archive_tag_retention_days as a named constant, a CategoryCrossPair key read off below 1 and lowered to 36500, shipped 0 in template.yaml with D1's comment. D3: the fabric verb in housekeeping.go listing origin's archive tags then records branches through the records store's namespace, dating per tag with by-SHA fetches, keeping undated tags and any slug with an origin records branch under any prefix, its selection in fabriccore at tier 0. D4: gitrepo's leased remote tag delete queuing one round request per tag, the push round's fixed per-push ref cap splitting one URL's queue across pushes with each ref answered, the verb's fixed batch count, and the destructive guard's token-scoped exemption row with the new token checked ahead of the whole-file allowlist's early return. D2: the prime dobby's daily job in its own dobbyengine file with its State field, UTC-day due, hourly retry, root-owner and pause gates, off-tick goroutine awaited by the binary check, log line and the new archive-tag-expiry hub event kind. D5: the compaction's added local rule with its keep conditions and the clone's existing-hub work count. D6: no push of tags origin lacks changes. Docs: template.yaml, internal/reportengine/doc.go, pattern/PATTERN-pair-remote.md, pattern/PATTERN-fabric-boundary.md and the PATTERN.md line of PATTERN-pair-remote
Exports: gitrepo's leased remote tag delete, called by the fabricengine expiry verb in housekeeping.go; the push round's ref cap, internal to gitrepo's round; fabriccore's origin expiry selection, called by the verb, and its local drop selection, called by the compaction in housekeeping.go and by clone.go's work count; fabricengine's origin retention key constant and its reader, called by the verb, the compaction, clone.go and beamcli's Enabled seam; the fabricengine expiry verb and its result type, called by beamcli's dobbyprime.go wiring of the dobbyengine job; hubevents' archive-tag-expiry kind, recorded by the dobbyengine job; dobbyengine's job deps and State field, set by beamcli and read by the dobby loop; all production callers land in this part

The part changes these packages:

- internal/gitrepo (about 220 changed lines)
- cmd/lym (about 70 changed lines)
- internal/fabriccore (about 130 changed lines)
- internal/fabricengine (about 520 changed lines)
- internal/dobbyengine (about 420 changed lines)
- internal/beamcli (about 40 changed lines)
- internal/hubevents (about 5 changed lines)
- internal/reportengine (about 5 changed lines)
- pattern (about 40 changed lines)
- PATTERN.md (about 2 changed lines)
