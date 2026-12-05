```yaml
lens: fix-consistency
outcome: reported
```

Task: check the F1 change (the `Fatalf` text at `scenarios_test.go:157`) through the fix-consistency lens.

No findings.

- The `Fatalf` at line 157 is the only place the message or `paneEndPolls` appears besides its definition and the loop at line 146, so no twin message was left stale.
- The new wording matches the loop condition at line 150, which requires both `Strands[0].Live` and `Listed[0].Live` to be false.
- The `paneEndPolls` comment at line 16 says "status reads". That is slightly narrower than a reading that also lists panes, but the fix did not touch it, so it is out of scope.

Further tool calls:
1. `grep -rn "no reading found\|paneEndPolls"` over `internal/testkit/tmuxrec/`, to look for twin messages or other users of the constant, which my context lacked.

Throwaway repositories created: none.
