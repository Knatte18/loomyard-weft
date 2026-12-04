---
round: 1
entries:
  - key: stopclass-actions-test-only-export
    status: closed
    finding: F1
    reason: "c5235d7a5 deletes Actions from actions.go and adds it to export_test.go as slices.Clone(actionOrder); RenderActions's doc now says the order of the table's rows and actionOrder is still ranged in production."
---
