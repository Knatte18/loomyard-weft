```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this round's fix changed.

no findings

I walked the changed branches against the code already in context and found no wrong result, broken caller or new test that passes with its defect in place. The PowerShell changes (`Get-Playing`, the age in `Send-Playing`, `Update-Preference` and the window look on each round) were only read, never run. F4, F5 and F7 have no test.

Extra tool calls: none.
