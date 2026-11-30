---
round: 2
focus:
  - "internal/loomshed/aheadcheck.go, startOver and writeVerdict: when SetAheadOf fails (for example ErrOwnerOriginUnreachable on a Bolt fetch), does the next Call still find what it needs to clear the board's ahead_of mark, including when every dependency has landed by then?"
  - "internal/loomrecipe/names.go, PastPlanApproval, with contracts/recipes/jacquard-recipe.yaml and the other recipes it serves: which rows does it report as past plan approval, including Code-Burler-Review and Code-Burler-Fix (reached by on_stuck) and Plan-Burler-Review and Plan-Burler-Fix, and does each answer match what the answer key means by a dependency sent back past approval?"
  - "internal/loomcli/aheadwiring.go, countsAsPlanned and aheadDependencies: which recipe judges a dependency entry with no recipe field, and does it match the one the board runs that entry under (board.default_recipe)?"
  - "internal/loomshed/aheadcheck.go, writeSnapshot, takeSnapshots and awaitApproval, and internal/fabricengine/recordsreads.go, pairRecordsTip: what does the run report for a snapshot plan that fails to parse, and for a pair worktree that exists but whose task branch cannot be read?"
  - "internal/shedrecipe/entries_aheadcheck.go, AheadCheckTable, internal/agentconfig/config.go and the agents.yaml it loads: does the check session's seat name a role that resolves to a skill list on every engine, and do the role-list tests cover it?"
  - "Tests in internal/loomshed/aheadcheck_test.go, internal/boardengine, internal/loomcli/aheadwiring_integration_test.go and internal/fabricengine/recordsreads_integration_test.go: do they drive the verdict gate's missing, invalid and valid cases, the rename, remove, prune and Sketch handling of ahead_of, a dependency with its own ahead_of, SetAheadOf's commit and no-change return over git, and a fetch by SHA of a tip absent locally?"
---
