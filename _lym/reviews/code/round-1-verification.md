---
round: 1
entries:
  - key: takeoverkit-single-importer
    status: closed
    finding: F2
    reason: "052ac0cd7 deletes internal/testkit/takeoverkit and its inventory row and section, retargets the pairteardown row, and folds the helper's one use into plantRunRecord, which sets status.Takeover before marshalling"
  - key: shed-test-handwritten-board-file
    status: closed
    finding: F3
    reason: "4e5bf09fe and 28942c862 replace json.Marshal, boardkit.BoardFile and gitkit.CommitOnBare in the row with boardengine's UpsertTask and SetStatusPushed on a second clone's board, which pushes the done entry to origin"
---
