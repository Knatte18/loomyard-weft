```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of this round's change set.

1. **LOW** — `_lym/landing/summary.md`, "## Tests"
   - **What is wrong:** the list "`TestGoDriver_Settle` gains these rows" was not updated for the three rows the fix added:
     - the pause holding a newer-copy hand-over, which then names the build deployed meanwhile;
     - the hand-over that cannot be recorded;
     - the unreadable settle records.
   - **Evidence:** the list still ends at "when the on-disk build cannot be read, it hands back", while `drive_test.go` now holds those three rows. The "Bounds" list in the same file names "the settle records cannot be read", and no listed test covers it.
   - **Related:** the closing sentence ("The settle test now wires `RecordHalt` … can fail or return the running build") also leaves out the new `deployedInPause` and `onJudge` fixture fields.

2. **LOW** — commit message of the third fix commit ("sheddriver: fix F2 — restore the class retrack on an unrecorded hand-over")
   - **What is wrong:** its body says "The previous commit dropped it by mistake", but the previous commit is `d338da3e8` (shedarbiter, F6), which does not touch `drive.go`.
   - **Evidence:** the line was dropped in `e6e9b4bfa`, two commits back (`git log --oneline -3` before the third commit showed `d338da3e8` on top of `e6e9b4bfa`).

The rest agrees: the `handOverOnNewerBoardCopy` and `handOverTo` doc comments, the newer-copy paragraph in `doc.go`, the `TestCall_SpawnPath` row and its summary bullet, and the new test fields' comments.

Tool calls: none.
