---
round: 1
focus:
  - "Rules kept: for each deleted or rewritten test and step in internal/hubgeom, does the new row or step still check the same rule on a fixture that still has the property the old one had (parent the pair was forked from, beam mark, pushed or unpushed state, records on disk)?"
  - "Slug reuse in TestParentOf: several role constants now share template pairs (otherName and beamPair are both the template beam). Does any origin-record rewrite change what another table row reads, and does each case still tell its rule apart from a passing accident?"
  - "State carried between folded steps: in TestBeamModes, TestGeometryOverRealHub and TestTaskSettingChain, does each later step reset every source it asserts on, including files, board records, origin records, logger capture and environment that earlier steps left, or could it pass or fail because of an earlier step?"
  - "Flow failure handling and isolation: does a failed step end its flow as the decision record asks, do cleanups run at the point the next step needs them, and are the parallel subtests and non-parallel tests still safe on the shared copy?"
  - "The hubtemplate registration: does the built template hold what its comments and the commit message say (which pairs are pushed, where each forks from), is every pair in it needed, and does it follow the repository's conventions for registered hub templates?"
  - "Comments and test docs: do the comments on changed tests, helpers and constants still match what the code does after the fold, and do they follow the comment convention?"
  - "Measure and description: does the change description state processes, git calls and top-level test counts before and after as the decision record asks, is there a clear drop in processes and git calls, and do its claims about what each test now does match the diff?"
---

Seed pass for round 1. The diff changes test files only and replaces per-test pair setup with one registered hub template, so the main risks are lost coverage through changed fixtures and state leaking between folded steps.
