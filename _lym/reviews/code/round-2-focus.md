---
round: 2
focus:
  - "Who releases a draft action: read contracts/stencils/autonomy/autonomy-kind-notice.md and actionNoticeLine in internal/dobbyengine/actionreports.go against the release-draft row in internal/stopclass/actions.go and PATTERN-autonomy-table. Settle whether each text agrees with the table at every autonomy level, for a draft action, an operator_release script and a failed action."
  - "Age cut-off on action reports: in tellAction in internal/dobbyengine/actionreports.go, settle which settled actions can be recorded as told with nothing sent, including one that StartNext fails late in a tick before the dobby is down for a long time, and whether the rows in actionreports_test.go and the package doc match that behaviour."
  - "Stop against a starting runner: in attempt.steps in internal/actionengine/runner.go, settle whether a stop landing at any point before the script starts ends the runner and frees both locks, on Windows as well as Linux."
  - "Settling a recorded success: in outcomeOf in internal/actionengine/keeper.go, settle whether anything can keep an action running past the 30-minute re-exec bound, such as an action.yaml that does not load."
  - "Wording of what the change tells the reader: check the refusals about a running action in internal/boardengine/actionguard.go, the text of contracts/stencils/autonomy/autonomy-action-operator-release.md against the frame in autonomy-verdict-orch.md, the PATTERN-action-scripts entry in PATTERN.md and its background file, the stopped_by output in internal/actioncli/stop.go and the start line in StartNext in internal/actionengine/keeper.go. Settle whether each states what the code and the other texts do."
---

The focus covers the places the fixes for this round are expected to touch.
