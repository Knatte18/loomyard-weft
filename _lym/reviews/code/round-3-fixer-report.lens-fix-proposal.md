Findings

1. LOW — `_lym/landing/summary.md:75`, "The fall plus those 363 reaches 684, past the target of 500."
   The line states 684 as the change's total, while the new text at lines 60-61 says the fall on the tree that lands is "somewhat below 321".
   Fix: qualify the line with tree `9c7c8085e` and say the total on the tree that lands is somewhat less.

2. LOW — `_lym/landing/summary.md:51`, the table headers "git after" and "fall".
   The table sits under text that now names tree `9c7c8085e`, but the "fall" cell still reads as the change's result.
   The bullet added below the table covers this, so it is a weak cross-reference.

No finding on the study outcome at `docs/research/test-git-call-sources.md:17-22` or the index entry at `docs/research/README.md:579`:
both name tree 9c7c8085e, both say the later commits went unmeasured, and "somewhat below 321" is made once in each.

Tool calls:
1. One grep over the three files for `684`, `321`, `4,720` and `final tree`, to see whether a sibling still states the unqualified figures.

Throwaway repositories: none.
