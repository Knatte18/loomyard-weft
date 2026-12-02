---
round: 1
entries:
  - key: dobbyengine-tests-fake-foreign-seams
    status: open
    reason: "This entry records F1, which the fixer's report does not list as fixed; no listed finding maps to it."
  - key: battencli-tests-handwrite-foreign-records
    status: open
    finding: F2
    reason: "b97b7bf2f moved the plan-ahead record and raddle state to UpdatePlanAhead and UpdateRaddleState, but TestVerifyRunning in internal/battencli/dobbynotice_test.go still writes verifytree's marker as raw content through writeRecord, and the approval file is still written as an empty file by writeRecord, which stays in the file."
---
