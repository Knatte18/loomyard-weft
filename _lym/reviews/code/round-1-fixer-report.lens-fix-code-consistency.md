```yaml
lens: fix-code-consistency
outcome: reported
```

Task: fix-code-consistency check of the F1/F2/F4 change set.

Findings whose set I left unchecked: none.

1. **LOW** — `internal/autonomyengine/release.go:187`, a sibling the fix left unchanged.
   - It still says "the board releases one it holds draft under a park once that park lifts".
   - That is no longer true for a beam-shape part whose park lifts while its project is no beam: the new `entry.HeldForBeam` guard in `releaseUnparkedRaddleParts` keeps it draft until `ReleaseRaddleParts` runs after the beam is made.
   - F1 corrected the same claim in `boardengine/doc.go`, `FileRaddle`'s doc and `loomshed/doc.go`, but not here.

2. **LOW** — `internal/boardengine/board.go`, the new line "A part held for a beam that is not made yet stays draft."
   - The code keeps the part draft whenever its project is not currently `Beam`. That includes a beam that was made and has since ended, since `beamend.go:17` sets `entry.Beam = false`.
   - The sibling docs say "while its project is no beam"; "not made yet" states a narrower condition than the code holds.

Checked and consistent:
- The `MoveInQueue` and merge writers of `Released` stamp only queued tasks or carry an existing stamp over, so they do not give a held draft a stamp.
- The reworded notice still matches the substring `loomshed/raddlefile_test.go:297` asserts.

Tool calls (no throwaway repositories created):
- grep for park/release prose across the repo, to find sibling docs my context had not shown.
- grep for `store.json` and `RaddleStoreEntry`, plus the `queue.go` release-stamp writers; my context had neither `MoveInQueue` nor docs of the record format.
- Filtered the first grep's saved output, which was too large to show.
- Read the matching lines of `autonomyengine/doc.go` and the store section of `boardengine/doc.go`, which my context did not hold.
