---
round: 3
focus:
  - "Test files of internal/fabricengine, internal/fabriccore and internal/fabriccli: measure the net line change with `git diff --numstat 42dbd22ee6018b107339fca2881c9ffb8da5d901..HEAD` and settle whether it meets the decision record's added entry that the restructure cuts fabric's test code and does not only move it, and the matching acceptance criterion."
  - "Every test or table row removed or folded to shrink those three packages' tests, including commit 829c80027 and any later commit: is each rule it held still held by a named test or row, no looser, that would fail if the covered code broke? Check engine reads, error mapping, mutation entries and effects, which a core table row may not reach."
  - "internal/fabricengine tests of the pull flow: does any remaining test pin the argument order of the `FieldParentTipAhead` read, and that `runPullHub` hands `opts.SkipGit` to the flow? Weigh each against the plan's named deletions and the test-economy rules."
  - "internal/fabriccore/pull.go, `pullRecordsVerdict`: does a table row cover a weft that is only behind and whose dirty read returns no path, which ends as `WeftWarned`?"
---
