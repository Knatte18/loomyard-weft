---
round: 1
entries:
  - key: redfirst-table-hand-builds-verifytree-result
    status: closed
    finding: F1
    reason: "7d254194f: redfirstrules_test.go builds the unjudged rows from failed(exitCode) with unjudged = true and drops the runner-crash row and both verifytree.Result uses; TestRedFirstGate_GitCases gains the crash-line, exit 5 row with wantTerminal, which passes at tier1"
---
