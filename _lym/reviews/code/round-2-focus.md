---
round: 2
focus:
  - "pattern/PATTERN-gate-slot.md, the parity list near line 69: does each sentence about a pair of callers, including the one naming `loomshed.NewVerifyGate`, sit under the bullet it describes, and is it true of the code?"
  - "internal/gateslot/config.go (`decodeGates`) and internal/gateslot/config_test.go (`TestLoadConfig`): does a test fail if config load stops accepting the lint name `tiers`?"
  - "internal/tierlint/lint.go and its doc.go: which directories does `Lint` skip, how does that compare with `skipDirNames` and `skipDir` in internal/testkit/scankit/scankit.go, and do the tests pin the behaviour?"
  - "internal/tierlint/lint.go (`Lint`) and internal/loomcli/linttiers.go with their tests: are the error returns and the verb's error envelope driven, and do the assertions distinguish one failure from another?"
---

These name the areas this round's findings touched, so the fresh review can check the text added there.
