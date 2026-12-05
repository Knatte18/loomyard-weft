---
round: 1
focus:
  - "internal/testkit/tmuxrec/scenarios_test.go, `session-ends` poll: does the new condition close the race between the listing read and the status read in `reading`, and can any other reading in the scenario (`started`, `stopped`) still straddle a pane end?"
  - "Same poll: when `reading` returns an error, `Strands` and `Listed` stay empty; does the loop still keep polling and still fail with a useful message when the poll runs out?"
  - "The `Root-Cause:` trailer of 542f3932d against the diff: does the trailer name the defect the one-line change removes, and does the commit message's account of the race match the order in which `reading` lists panes and reads status?"
  - "The comment the diff adds above the condition: does it follow the repository's comment conventions and state only what the code does?"
---

The diff is one condition in one test scenario.
The decision record asks for no red-first test, so a missing test is no finding.
