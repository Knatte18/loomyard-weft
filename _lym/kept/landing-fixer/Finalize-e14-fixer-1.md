verdict: fixed

## Parent changes

## Fixes

- `44f028175` fixes `TestCLIForm_EveryCommand`: `lym loom start`'s Long help was 2202 bytes against the 2000-byte cap. It shortens the `driver_starting` paragraph and drops the stored-decision-record refusal sentence, which the loomcli package doc already covers.
- `78ab8d286` fixes `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: `internal/battencli/wire.go` (1913 lines, entry 1908) and `internal/battenshed/innerrun.go` (1311 lines, entry 1293). It moves `childSpawnError`, `childRefusalOwner`, `childRefusalKind` and `maxChildOutputInError` into `internal/battencli/childspawnerror.go`, and the spawn-confirmation marker (`SpawnConfirmedFile`, `spawnConfirmed`, `recordSpawnConfirmed`) into `internal/battenshed/innerrun_spawnconfirm.go`, unchanged. It lowers the two entries to the new counts, 1824 and 1275. Both tests pass in tier 2, and the battencli, battenshed and loomcli tests pass in tier 0.
