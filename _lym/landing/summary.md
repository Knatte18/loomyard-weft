# Expire the records store's origin archive tags past a hub-wide retention

The records store's `archive/<slug>/*` tags on origin keep run records that no branch reaches, and until now no code ever deleted them.
This change adds a hub-wide retention for them, off by default, and a daily job of the prime dobby that deletes the tags past it.
Each machine's records store then drops its own copies of the tags origin expired.

## What changes

- **Config.** `fabric.origin_archive_tag_retention_days` is a new cross-pair (hub-wide) key, shipped as `0`.
  A value below 1 is off; one above 36500 is lowered to it.
  `Config.OriginArchiveTagRetention` reads it.
  The template comment warns that the deletes are irreversible.
  It also says that `lym report` and the fixer tally lose a run once its tag is gone from origin and from the reading machine,
  and that a tag's age is its run's last record commit, so a long-idle run loses its records at the first attempt after its teardown.
- **Rules (`fabriccore`).** `OriginArchiveTagsToExpire` picks the origin tags to delete.
  A tag goes only when its slug parses, its date was read, the date lies before the cut (a tag at the cut stays), and origin holds no records branch of its slug.
  A records branch made under any prefix counts: its name, with the records suffix removed, must end in the slug.
  `OrphanedArchiveTagCopies` picks the local copies to drop: tags past the origin retention that origin no longer holds.
  It keeps a copy for an unread origin, the removed slug, a slug with a pending-teardown record or a held teardown lock, and a slug with an origin records branch.
- **Git (`gitrepo`).** `DeleteRemoteTagsLeased` deletes tags on a remote, each under `--force-with-lease` on the commit the caller read.
  It queues one push-round request per tag before the round runs and answers each tag on its own.
  A moved or vanished tag answers `ErrLeaseRejected` and holds back no other tag.
  The push round now sends at most 64 refs per `git push`, splitting a larger queue for one URL across several pushes.
  The cap keeps the command line within Windows' limit.
- **Verb (`fabricengine/housekeeping.go`).** `ExpireOriginArchiveTags` lists origin's archive tags first, then its records branches, through the records store's namespace, so both hub layouts share the code.
  It dates each tag by its commit, fetching commits only origin holds by SHA in one fetch that writes no ref.
  A tag whose fetch or log read fails is kept, and the attempt goes on with the rest.
  The deletes go out in batches of 32, and a `proceed` callback runs before each batch.
  It returns counts of tags deleted, kept and refused.
- **Local copies.** With the origin retention on, the records store's daily compaction after a removal also drops local tags under `OrphanedArchiveTagCopies`.
  It deletes them with `update-ref -d` on the commit read.
  The pending-teardown slugs come from the record file names.
  A teardown lock is probed shared, and only when its lock file already exists.
  The existing-hub check of a clone (`hubWorkOriginLacks`) counts such a discarded copy as no work.
  A retention that is off or unreadable counts it as work, as before.
- **Dobby.** `archivetagexpiry.go` follows the board squash job's shape: it is due once per UTC day, and its memory lives in `State.ArchiveTagExpiry`.
  An attempt starts only with the retention on, the root not owned elsewhere and no hub pause.
  It runs off the tick, and the binary check waits for it.
  A listed attempt ends the day whatever its deletes did.
  An unlisted attempt, or one that a pause or shutdown stopped before its deletes, is retried at most hourly.
  Each attempt writes one log line.
  A changed outcome, or the first of a new day, records an `archive-tag-expiry` hub event that names the counts.
  `beamcli` wires the job into the prime dobby only.
- **Guard.** `cmd/lym/destructiveguard_test.go` bans `.DeleteRemoteTagsLeased(` in `internal/fabricengine`.
  It checks that token in every file, the whole-file allowlisted ones included, before the allowlist's early return.
  A new token-scoped exemption admits the token in `housekeeping.go` alone, and every other banned token stays barred there.
- **Docs.** `PATTERN-pair-remote`'s "Archive tags are kept" section becomes the expiry rule, enforced by the guard within the package.
  `PATTERN-fabric-boundary`'s Store housekeeping and Destruction chokepoint sections name the origin expiry and the token-scoped exemption.
  The `PATTERN.md` line, the `fabricengine` and `reportengine` package docs, and the dobby doc are updated to match.

## Design decisions

- The key is hub-wide and ships off, as `fabric.bolt_squash` did, because the delete is irreversible and every machine shares it.
  The existing `fabric.archive_tag_retention_days` stays a machine key that governs local copies only.
- The verb takes no teardown lock, because that lock is machine-local.
  Two safeguards cover a teardown on another machine instead: tags are listed before branches, and every tag of a slug whose records branch still stands is kept.
  A tag that another deleter or a push-back moved is caught by the lease.
- Tag pushes that run before an origin branch delete are unchanged: `CleanupRemoteWarp`, a teardown child's push and the owed-tag push.
  A stale copy one of them pushes back is past the retention, and the next daily attempt deletes it again.
- The code store's archive tags and the `archive-owner/` tags are out of scope and never deleted on origin.
- Turning the retention on for a hub is left to whoever runs the hub; this change ships the key off.
- The verb records no mutation entries.
  The local tag deletes in housekeeping record none either, and the counts reach the dobby log and the hub event.

## Testing

- Tier 0: `fabriccore` tables for `OriginArchiveTagsToExpire`, `RecordsBranchStems` and `OrphanedArchiveTagCopies`.
  They cover past the cut, at the cut, an undatable tag, an unparsable slug, a records branch under either prefix, origin holding the tag, the removed slug, pending, locked and an unread origin.
  There are also a table for `OriginArchiveTagRetention` (unset, negative, 1, 90, 36500 and 36501), `TestExpireArchiveTagsDaily` for the dobby job, and `TestDestructiveGuardFailures` for the guard.
- Tier 1: `TestDeleteRemoteTagsLeased` checks per-tag outcomes in one leased delete (deleted, moved and refused, absent and refused).
  It also checks that 65 tags go out in exactly 2 pushes, counted by a pre-receive hook.
- Tier 1: `TestExpireOriginArchiveTags_DeletesOldTagsOnOriginAndTheirLocalCopies` runs over both hub layouts.
  Origin holds more old tags than one batch (some held only on origin), young tags, and slugs whose records branches stand.
  One old tag is moved on origin before the deletes and is refused.
  A removal's compaction with the retention on then drops the local copies and keeps a pending slug's tag.
- Tier 1: `TestCloneHub_ResetCountsOnlyTheArchiveTagsOriginExpiryDiscarded` checks the existing-hub work count with the retention off, on, with a pending record, and with an unreadable config.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
