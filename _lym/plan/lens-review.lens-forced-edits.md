```yaml
lens: forced-edits
outcome: reported
```

Lens forced-edits: for each change a card makes, check the callers, tests, comments, docs and registrations it forces that no card lists.

1. LOW — Card 5, fabricengine doc. Card 5 puts `internal/fabricengine/doc.go` under **Extends:** and only adds a paragraph. Its allowlisted leased force-push in `boltsquash.go` makes an existing sentence wrong, and that sentence has to be rewritten, so the doc belongs under **Edit:**. Evidence: `internal/fabricengine/doc.go:42` reads "destroy.go is the one file that performs a destructive primitive." Card 9 makes the same correction in the PATTERN background (`### Destruction chokepoint`), but nothing corrects the package doc.

2. LOW — Card 5, export_test.go. Card 5 adds `SetBeforeSquashPush` to `internal/fabricengine/export_test.go`, but that file's header comment lists every hook it exposes, and no card lists the comment. Evidence: `internal/fabricengine/export_test.go:1-3` reads "Those are the lock-wait hook, the takeover landing's push hook, the local drop with its hook, and lock paths…". The squash push hook goes missing from that list.

3. LOW — Card 4, housekeeping.go header. Card 4's Intent says "the file's header comment gains the reflog expiry". Its targets name only the `expireRealignedReflogs` Create handle and `internal/fabricengine/doc.go`, so that comment edit has no target. Evidence: `internal/fabricengine/housekeeping.go:1-9` lists the steps (gc, repack, archive-tag deletion) and closes with "gc deletes only unreachable objects older than a day and expired reflog entries." The new expiry drops reachable-history entries at once (`--expire-unreachable=now`), so that sentence becomes incomplete.

4. LOW — Card 5, sync options (behaviour seen while tracing callers). Card 5 calls `b.Push(SyncOptions{})` and `b.Pull(SyncOptions{}, rec)`. The one existing dobby caller of the Bolt pull passes `fabricengine.EnvSyncOptions()`, so the skip-git and skip-push env switches that hold every other dobby Bolt sync would not hold the squash's push and pulls. Evidence: `internal/beamcli/dobbybolt.go:20` reads `fabricengine.NewBolt(boardDir).Pull(fabricengine.EnvSyncOptions(), rec)`. The fix is either to take the options from the caller (`hubBoltSquash`) or to state the choice in the card.

Calls made beyond my context:
- Resolved the plan's remaining glyphs with `lym quarry` and read the package clauses of export_test.go, cachetrim_test.go and firstparentreads_integration_test.go. My context did not hold their resolution or their packages.
- Read `seam_enforcement_test.go`, searched the tests for `TrimBuildCache`, and searched for lists naming `KindReportFlush` or fabric keys. This checks whether a new seam, kind or key must be registered somewhere.
- Read the fabric `wantMachineKeys` list in `configreg_test.go` and grepped beamcli doc and the cmd/lym tests for fast-import or update-ref bans. This checks whether the new key or the git writes are pinned by a test.
- Found which method holds the binary check (`daemon.loop`), searched for cross-pair key lists, and read the fabricengine doc lines and the housekeeping header. This verifies card 7's `daemon.loop` target and the doc sentences cards 4 and 5 change.
- Searched for per-kind switches outside hubevents (reportengine digest) and fabric key lists in fabricengine and hubreconcile tests. This checks for registries the new kind or key must join.
