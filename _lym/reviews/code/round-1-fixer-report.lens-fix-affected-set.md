```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

**F1:** `moveLine` has one caller, `farmchoice.go:110`, and the call was updated. No test calls it directly. The only test asserting a move line, `farmrun_integration_linux_test.go:587`, asserts the farm-to-this-machine wording, which the change leaves alone. The finish-comparing text at `farmchoice.go:329` is the only other place that prints a move with a finish reason. A pinned run can only reach it by moving to this machine, where the pin never applies.

**F2:** `gateslot/doc.go:82-83` was the only prose restating the finish rule. `chooser.go:93` is `ChooseMachine`'s own doc, which already covers the pin per the review. No other `.md` or `.go` file restates the rule.

Throwaway repositories created: none.

Tool calls:
1. Grep: refused, the tool is unavailable here.
2. `grep -rnE` over `.go` and `.md` files for the move-line and finish-rule phrases. My context held no search of these sets.
