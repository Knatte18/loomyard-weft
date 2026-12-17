---
round: 1
entries:
  - key: keeper-hold-command-literal-repeated
    status: closed
    finding: F1
    reason: "1fd2c8f93 declares farmKeeperHoldArgs in internal/gatecli/farmssh.go; farmKeeperCommand and step 7's stop filter both read {hold}, which fill replaces in each, with the doc comment and test placeholder list updated; d50da6bf9 keeps it so"
---
