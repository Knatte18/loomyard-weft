```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals behind the findings fixed as proposed (F2, F4, F5, F7, F8). F1, F3 and F6 were fixed differently, so I left them out.

- **LOW**, `_lym/landing/summary.md`, `## Merge danger` (F8): the line now reads `**Blast radius:** hub`, but the prose under it still argues only for a board-wide reach. Its one fault sentence is "A fault in the board's write section or its pull and push paths would hit every board write." It never says that `hubevents.Replayer` runs in Bolt replays that meet a record commit, that its `Apply` error fails the push of everything in Bolt, or that `Bolt.Push` also changed for the config reconcile. Those are the review's reasons for `hub`, and the proposal changed only the label.

I built no breaking case for the other proposals:
- **F2:** the row failed in the red-check with the registration removed. It covers only a record-only commit (add/add), not a mixed whole-tree commit, and the proposal asked for no more than one row.
- **F4:** no breakage found.
- **F5:** registration replaces by name and the record's claim overlaps no other replayer's, so the added calls change nothing else in the shared test binary.
- **F7:** single-draft appends keep the clock's time, and I found no consumer that relies on the drafts of a batch sharing one time.

Tool calls: none. No throwaway repositories created.
