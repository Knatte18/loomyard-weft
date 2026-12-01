```yaml
lens: fix-claims
outcome: reported
```

Lens fix-claims: I checked whether each claim the fix added or rewrote in cards 4 and 11 holds against the code at HEAD.

**One finding:**

- **LOW.** Card 4's ImpactSummary now says `TestAnchorChange` "keeps the wording that tells an engine branch's refusal from the one that follows it".
  This is imprecise for the two held-lock rows the Intent keeps.
  Their wording tells apart the two arms of `heldMoveRefusal`: `internal/fabricengine/moverecord.go:72` gives the "in progress in process" text and `internal/fabricengine/moverecord.go:91` gives the "is starting in another process" text.
  It does not tell one refusal from a later one.
  The ImpactSummary leaves that out.

**Claims that hold:**

- **Card 11, `--no-carry`:** the flag exists (`internal/gatecli/cli.go:142`).
  The `Green record` section of `internal/gatecli/doc.go:414` says green is carried "at every site and manual run alike".
  Package entries cover their packages (`internal/gatecli/doc.go:424`), which supports the claim that a first run can skip packages.
- **Card 4, reserved segment:** `validateAnchorTarget` checks for links over the pair's warp worktree (`internal/fabricengine/anchortarget.go:37-53`).
  The test puts `.scratch` under `PairCodeWorktree` (`internal/fabricengine/anchorchange_integration_test.go:139`).
  With the reserved case removed, the `isLink` case in the same switch refuses it.
- **Card 4, empty marker:** `BeginAnchorChange` calls `refuseEmptyOwnMarker` at `internal/fabricengine/anchorchange.go:102`.
  `start` reaches `refuseUnsettledMoveSource` at `internal/fabricengine/anchorchange.go:178`, and that function flags a changed marker (`internal/fabricengine/anchortarget.go:139-140`).
  This is consistent with the claim, though I did not trace every read in `start` before line 178.
- **Card 4, restore failure:** without the check for `.lym` under both anchors, `moveLymDir` renames `.lym` onto a non-empty `.lym`, and that rename fails (`internal/fabricengine/anchorchange.go:332`).
  The `by hand` text appears only in the both-`.lym` refusal (`internal/fabricengine/anchorchange.go:287`), so asserting it tells the two refusals apart.
- **Card 4, held-lock arms:** this matches `internal/fabricengine/anchorchange.go:159-165` and the test's wants at lines 392 and 402 of `internal/fabricengine/anchorchange_integration_test.go`.

**Tool calls:**

1. `internal/fabricengine/anchortarget.go:20-45` and `requireTrackedAnchorDir`: my context lacked the head of `validateAnchorTarget`, which shows which tree the link check reads.
2. `refuseUnsettledMoveSource` and its call sites in `internal/fabricengine/anchorchange.go`: my context lacked them, and the empty-marker claim rests on them.
3. `moveLymDir` and the restore-failure row at lines 600-625 of `internal/fabricengine/anchorchange_integration_test.go`: my context lacked them, and the restore-failure claim rests on them.
