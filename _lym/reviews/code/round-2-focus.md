---
round: 2
focus:
  - "internal/loomshed/dependencyawait.go (`realign`, `recordEntries`, `reAlignPlan`): for a crash, error or cancelled context at each step between writing the realigned mark and the row's final status, does the next call still record the proposed entries once and still report an over-cap or failed outcome? Settle it against both the working and the committed plan-ahead record."
  - "internal/shedrecipe/entries_dependencyawait.go (`fillRealignSeams`) and internal/landingshed (`RunAheadAlign`): what does the fixer receive, and what reason reaches the operator, when the merge record or its task base is missing or an attempt record does not decode?"
  - "Tests over Dependency-Await's re-align in internal/loomshed, internal/loomcli, internal/shedrecipe, internal/landingshed and internal/driftengine: does each acceptance criterion about recording, re-capture, fixer attempts and resume have a test that drives the real code rather than a fake that does the behaviour itself?"
---
