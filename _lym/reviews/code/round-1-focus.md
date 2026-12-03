---
round: 1
focus:
  - "`internal/fabricengine/pull.go`, the removed `Fabric.warpWorktreeDirty` against the pull dirty read through `snapshotReader.dirty`: does pull still refuse before a `ResetHard` over the same warp state (scope, path, error handling) on every path that advances the warp?"
  - "The whole repository outside `_lym`: does any comment, doc or spec still name the removed method, or rely on a statement that only its removed doc comment carried (why untracked files are no reason to refuse a pull)?"
  - "The board entry offers removal or a first caller: does the diff take one of them without leaving a helper or import dead, and does the production-reachability complaint the entry quotes go away?"
  - "The commit messages of the review range against the rubric's `Root cause of a bug fix` dimension: does the entry under `## Goal` ask to fix a bug, and if so what do the commits carry?"
  - "`_lym/landing/summary.md`: check each claim against the code (unchanged pull behaviour, the helpers' other callers, the design decision's reason), its `## Merge danger` door and blast radius against what the diff can break, and its wording against the `Names of the tooling` dimension."
---

The range is a single deletion in one file, so round 1 is about equivalence with the surviving read path and the surrounding record: references, commit trailers and the change description.
