---
round: 2
focus:
  - "internal/loomcli/smoke_helpers_test.go: verbsStubClaudeEnv names LYM_SHUTTLE_CLAUDE as a constant. Settle whether any spelling of that variable is still a string literal, in claudeConfigWithBinary's binaryValue or anywhere else in internal/loomcli, against PATTERN-code-conventions' rule that a name that can go stale is one named constant."
  - "internal/loomcli/lintfamily_integration_test.go#lintStepCommentsAndOverview: the deleted lintcomments_integration_test.go ran lint-pattern over an untouched PATTERN.md with CRLF line endings and expected success. Settle whether the folded lint family still covers that verb-level case, and whether _lym/landing/summary.md's account of dropped steps matches."
  - "internal/loomcli/builderbudget_test.go: builderCallCap. Settle whether the cap equals the count of hubforge builder call sites left once dead helpers such as forgeRaddleRun in readsfamily_pairhub_test.go are gone, and whether the figure quoted in _lym/landing/summary.md, in the preamble of docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md and in docs/research/README.md agrees with it."
---

Round 2 should check these three sites closely. The first is the PATTERN-gated constant.
The second is a test case the fold may have lost.
The third is a cap figure that is quoted in several places.
