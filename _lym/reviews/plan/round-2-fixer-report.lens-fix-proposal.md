```yaml
lens: fix-proposal
outcome: reported
```

No findings.

I challenged each proposal the fixer carried out and could not build a case where it goes wrong:

- **F16 (card 6):**
  - The `FieldReplayEnd` reader records `KindCommitsDropped` before it reads the end tip.
  - A failed baseline read restores without asking for the end tip, so nothing is recorded. That matches `replayBolt` returning at `replay.go:809`/`813`, before `:827`.
  - A failed end read records the entry and then restores. That matches `:827-833`.
  - Recording the entry in `runReplay` after the flow instead would put it after the restore's entries, which would change the printed order. The reader is the right place.
  - Dropping the weft end read breaks nothing: no other card relies on `FieldReplayEnd`, `FieldReplayBaseline` or a weft end tip.
- **F17 (card 7):** every early stop reading the weft branch with no fetch matches `pullWeftArm`. It reads `f.records.CurrentBranch()` on any anchor stop (`pull.go:301-310`), and `weftAnchorStopBeforePull` returns before `Fetch` on the move-record and empty-marker stops (`pull.go:136-141`). No other card names `FieldWeftStops` or `FieldWeftFetch`.
- **F18 (card 11):**
  - Asking for the on-disk names a second time, whatever the wire's outcome, matches `repairPairWiring`. That function runs `wireScratchLink` and `applyStaleRemoval` even after it has set `pr.Error` (`reconcile.go:268-286`).
  - The step 5 marker read already asks one field twice, so this follows card 11's own pattern.
  - `fslink.CreateDirLink` does create the link's parent directories (`fslink_linux.go` doc comment, `prepareLink`).

Tool calls:
1. Grepped `pull.go` for `pullWeftArm`'s handling of an anchor stop: my context held `weftAnchorStopBeforePull` but not its caller's branch read.
2. Grepped `_lym/plan/` for the changed fields in cards other than 6, 7 and 11: my context held only those three cards.
