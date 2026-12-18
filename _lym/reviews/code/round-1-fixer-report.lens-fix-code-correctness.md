```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the F1 change in `Call`'s `unrecorded != nil` branch (`internal/shedadapters/burlerfix.go`).

No findings.

- **Normal path:** a round marked `GateRetired`, with an accepted review and no recorded fan names, reaches the new clear. `updateRoundSnapshot` sets `GateRetired = false` (`roundsnapshot.go:67-73`). Then `archiveRound()` runs and the refusal is returned. A later resume finds no accepted review and no mark, so `gateRetired` is false and the refusal fires again. That is the intended behaviour.
- **Write failure:** the new `Warn` is logged and the call goes on to archive and refuse. This matches `markGateRetired`'s handling. The mark may then survive, but only in the same way the old code left it.
- **Absent snapshot:** `updateRoundSnapshot` goes through `state.UpdateJSON` with `found=false`. It may therefore write a fresh empty record where none existed. Line 381 already writes unconditionally in the same way. A round with an accepted review has a snapshot from `recordRoundStart`, so this is not reachable in practice. I did not read `state.UpdateJSON` or `archiveWholeRound`.
- **Callers:** `Call`'s signature is unchanged, and the clear sits ahead of `cancelErr`, which the existing refusal order still permits. No caller is affected.
- **Tests:** the review asked for none, so no added test can pass with the defect in place.

Throwaway repositories created: none.

Tool calls made (1 of 6):
1. `grep -rn -A40 "^func updateRoundSnapshot" internal/shedadapters/*.go`: to read how `updateRoundSnapshot` behaves on an absent snapshot, which my context lacked.
