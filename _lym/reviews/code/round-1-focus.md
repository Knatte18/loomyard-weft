---
round: 1
focus:
  - "internal/boardengine/board.go Prune: the store directories are removed in afterSave, outside fn. Settle whether the background sync's commit stages the deleted raddle/<sketch>/ files on the Bolt, and whether a prune that removes only stores and no entry (boardWriteDraft reports no change, so no event) still gets that deletion committed and pushed."
  - "internal/boardengine/raddlestore.go offBoard: it judges every store entry, not only the Sketches this prune touched. Settle whether a store whose Sketch and filed entries were never on this board, or whose run is still in flight, can be removed while a reader (FileRaddle's done marker, the slug guard in checkNewSlugs) still needs it. Also settle whether a dry run and an apply agree on raddle_stores when ReadRaddleStore fails."
  - "internal/reportengine/raddle.go listStoredSketches: settle whether walking the first parent only misses a store.json deletion that reached the board branch through a merge, such as a prune on another machine pulled in. Also settle whether reading store.json at commit.SHA to test for deletion is correct, and whether a Sketch slug that is reused or deleted twice yields duplicate or wrong rows."
  - "Tests (board_test.go, raddle_test.go, runlock_test.go, raddleproposal_test.go): settle whether the new tests exercise the removal path end to end (store kept while a filed entry remains, removed once all are gone, dry run removes nothing) and the report's read of a removed store from history, and whether the edited existing tests still check what their names say."
  - "internal/cleanupcli/segments.go and internal/battencli/land.go: settle whether the cleanup segment should surface raddle_stores as lym board prune does, and whether docs/overview.md, boardengine/doc.go, reportengine/doc.go and the CLI help agree with the behaviour."
  - "Commit messages, especially 803c0d186's 'fix:' prefix: settle whether they follow the repository's commit conventions and describe the change accurately."
---

The decision record carries only the goal: prune removes a Sketch's raddle store once neither the Sketch nor any entry it filed is left on the board, and `lym report raddle` reads removed stores from the board branch's history.
The entries above are where the diff's correctness depends on the board's commit path, on the store's other readers, and on how git history is walked.
