---
round: 2
focus:
  - "internal/dobbyengine/piecer.go PiecerRun: settle whether a live piecer is given its run when an ended piecer's unsettled entry in the dobby's state record carries the same strand name, since reed reuses a freed name and an entry outlives its strand until its deadline. Check the lookup rule, its doc comment, and the test that pins it in internal/tendercli/cli_test.go."
  - "internal/tendercli/cli.go refuseCaller: settle whether a piecer can still reach other runs through the sandbox check after its own-run check refuses it, and whether cli.go, internal/tendercli/doc.go and _lym/landing/summary.md agree on that reach and on the way forward a piecer's refusal names."
  - "docs/overview.md tender entry: settle whether the stated caller reach covers a piecer, against the piecer section of the same file and internal/tendercli/cli.go."
  - "_lym/landing/summary.md Merge danger: settle whether the stated door matches a key added to the dobby's state record that a separate lym process reads."
---
