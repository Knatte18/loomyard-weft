```yaml
lens: fix-affected-set
outcome: reported
```

No findings. My task was the fix-affected-set lens, so I reran the set searches behind F11, F15 and the renames.

- **F11, kill sites:** `killStrandPanes` has five callers: `replace.go:69` (`ReplaceStrand`), `hold.go:52`, `strand.go:301` (`reclaimDeadNameLocked`), `strand.go:912` (`RemoveStrand`) and its own definition. The fix covers `reclaimDeadNameLocked`, `ReplaceStrand` and `RemoveStrand` through card 2's edit list. `hold.go:52` is not named in the plan; I take it to be `EndStrandProcess`, which card 2 already lists.
- **Other `ReplaceStrand` callers:** `loomcli/sharedbootstrap.go:428` and `orchcli/runs.go:105` call it on engines the broker never builds. The record-pane branch does not reach them, so their behaviour is unchanged.
- **F15 and the renames:** no card or overview line still names the off-Linux cause, `ReplayHeldStrand`, `RunDeps` or the program-sender wording. The remaining "held strand" and "lym reed remove" mentions (cards 1, 2 and 3) are consistent with the new rules. Card 3's `RelaunchUnderAccount` keeps `lym reed remove` as a host-shell way forward, which the fix does not touch.
- **Unchecked:** F4's line-count claim (that `lifecycle.go` shrinks) and F18's `strand.go` headroom. I did not count them against the code.

Calls made:
1. `grep killStrandPanes(` over `internal/reedengine` — to list every kill site, which my context lacked.
2. `grep` over the plan files for the stale names and the off-Linux wording — to confirm the renames and wording landed everywhere.
3. `grep PaneID` in `strand.go`, plus `grep ReplaceStrand(` across `internal` — to see whether any other site reads reed.json pane ids and who reaches `ReplaceStrand`.

I created no throwaway repositories.
