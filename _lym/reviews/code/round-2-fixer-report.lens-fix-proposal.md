```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F2 proposal (restore the corrupt-token loop in `TestFarmListenAuthenticatesTheFarm` and reword the summary line).

No findings.

- **Wrong-error cases:** The wanted text, "holds no farm token; way forward: remove that file", comes only from `pair.go:354` and is printed only on the `ListenTokenInvalid` path (`farm.go:133-134`). A swap of `TokenUnreadable` and `TokenInvalid` prints "cannot read the hub's farm token" instead. The red-check showed that case failing, so the rows catch a miswired `errors.As` switch.
- **Side effects:** Each loop pass refuses before any listener or farm starts, so the loop leaves no process behind. The valid token is written after the loop, so the later flow is unchanged.
- **Row validity:** "11" is a truncated token and `strings.Repeat("zz", 32)` is a non-hex token of full length. Both are inputs the base test drove, and the gate run passed with them.
- **Summary text:** "It keeps the truncated-token and non-hex-token refusals." matches the test. `lym loom validate-description` returned ok.

Tool calls: none, because my context already held every changed file and the gate and red-check output.
