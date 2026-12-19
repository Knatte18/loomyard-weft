---
round: 1
entries:
  - key: cleanup-origin-only-keep-rules-untested
    status: closed
    finding: F1
    reason: "eac2af6dd restores in CleanupRemoteSweepsAWeftBranchOnlyOriginHolds the no-board-file pass, the review-kept and unmarked-tag set-aside tags, both boards and the unlisted-name assertions; the summary.md Cleanup bullet now names only the origin-only dry run"
  - key: cleanup-remote-warp-unlanded-read-untested
    status: closed
    finding: F2
    reason: "eac2af6dd restores squash-merged and never-merged, both CommitOnBare calls, the merged-PR stub and the apply-run entry and origin asserts; b65ab09cb also adds the open-PR step's dry run, against 'Keep the dry run dropped', which only adds coverage and leaves the apply asserts intact"
---
