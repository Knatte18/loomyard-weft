---
round: 1
focus:
  - "Target accounting in _lym/landing/summary.md, `Measured git processes`: the fabriccli fall of 321 is added to 363 counted in tests that still build their own hub, to reach 684 against the target of 500. Settle what the decision record's `the rest from per-test census counts` counts (git processes removed, or git processes still spent), and whether the description's claim about the target follows from its figures."
  - "battencli scope: the diff moves two catch-up tests onto one template. Read the Goal and the measurement decision (`restructure it`) against the package's tests and settle whether tests that build the same hub, or repeat verb runs, were left ungrouped, and whether the description, docs/research/test-git-call-sources.md and the index entry say accurately what was and was not done."
  - "fabriccli scope: check the remaining per-test hub and pair builds against the Goal (group by hub, fold repeated verb runs, split single-test scenarios) and check each `why it stays` reason in the description's table against the test it names."
  - "Anchor pair-move steps in internal/fabriccli/anchor_integration_test.go: sub/ is now tracked on the pair's warp with an unpushed commit, not on the prime, and each step has its own hub. Settle whether each step, the killed-move resume and the child merge in particular, still exercises the state its name and comments claim, and whether newAnchorPairHub's trace-sink handling matches what newAnchorCLIHub guarantees."
  - "TestCommand_RemoveScenario over landedPairHub: compare each step's starting state with what the old shared hub gave it (pushed refs, ledger entries, records-store contents, board entries left by earlier steps, FABRIC_SKIP_PUSH at build time versus removal) and settle whether any assertion now passes trivially or no longer distinguishes the case it names."
  - "Dropped verb runs in TestCommand_HubMutationScenario (the `add` and the `remove` around the push-and-unwire step): settle whether either was the only check of a behaviour, including anything later steps relied on it to leave behind, and whether the scenario's header comments still describe it."
  - "Measured figures: check that the tree of the after run and the fabriccli census is the final change per the decision record's `After run moves to the final tree` entry, and that the figures in the description, the study and the index entry agree with each other."
---

Seeded from the decision record and a read of the committed diff and the change description; nothing has been judged yet.
