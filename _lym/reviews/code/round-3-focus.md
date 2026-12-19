---
round: 3
focus:
  - "Does the latest tier1 git_calls record for internal/battencli (lym gate report --slug battencli-broad-flow-tests, package_costs), measured on the current tree, reach 4,238 or less, half of the 8,476 baseline? If not, does a ruling in the decision record drop or change the halving bar the board entry's Done when asks for?"
  - "Do docs/research/test-git-call-sources.md (preamble, line 29), its index entry in docs/research/README.md (line 598) and the To check bullet of _lym/landing/summary.md all give the same latest measured figure, and claim no more than it shows?"
  - "For any further flow merging under internal/battencli (the integration test files teardownflow, createflow, passgate, landpull, pairflow, runshedflow, readoptflow and catchupflow): is every assertion of the merged tests still made, does each step restore the shared-hub state a later step reads (also on failure), and is each replay or seam installed after its hub copy?"
---
The halving bar is the one item still open.
Further merging would be new test code over shared hubs, so coverage and state isolation need a fresh look.
