---
round: 2
focus:
  - "internal/fabricengine: compare initQuietBare in seedlocalbares.go with autoGCOffSettings in housekeeping.go, and check whether any other site in the diff's packages spells the gc.auto / maintenance.auto pairs as a repeated literal (PATTERN-code-conventions)."
  - "internal/gitrepo/pull.go, Fetch and fetchesInOneRun: does every git config that changes what a plain `git fetch` does (fetch.all, the pruneTags keys, refspecs, the branch's remote) keep the same behaviour on the one-run path, and do the doc comments, file header and internal/gitrepo/doc.go say what the code does?"
  - "Text that describes changed behaviour: the StageAndCommit doc comment in internal/gitrepo/gitrepo.go on which hooks run under lym's git, and pattern/PATTERN-test-isolation.md against internal/hubforge/doc.go on how a template copy writes its folded board commit."
  - "_lym/landing/summary.md: does it report before-and-after package_costs git_calls figures for internal/boardengine, internal/loomcli, internal/battencli and internal/landingshed, as the task's goal asks, and does the `## Merge danger` blast radius cover what the diff can break, including fabric's disableStoreAutoGC?"
  - "cmd/lym/main_integration_test.go, TestBinary_RunsFabricVerbsWithTheSeamsInstalled: which change, if any, makes the added testmain.KillPushersOnCleanup necessary, and does the change description account for it?"
---
