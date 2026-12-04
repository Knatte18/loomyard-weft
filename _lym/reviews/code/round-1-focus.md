---
round: 1
focus:
  - "internal/farmserve/dotnet.go, language.go, provision.go: do the runtime libraries reach the farm's package install for a .NET caller only, and is the package list deduplicated against `gate.farm.packages`? Does the Go path stay unchanged?"
  - "internal/farmserve/dotnet.go: are `libunwind8` and `libicu-dev` the right package names for the distributions the farm provisions, and does a missing package fail the provisioning with a readable error?"
  - "internal/gatecli/failurereport.go: does the report name the log's last error line only for a farm run that read no test, and what does it do when the log is empty, has no error line, or the line is very long?"
  - "Commit trailers: does each `Root-Cause:` name the defect its diff removes, and do both fixes cover the two ideas in the board entry's `## Goal`?"
  - "docs/gate-farm.md and docs/overview.md: do the doc changes match the new provisioning and report behavior without naming the tooling that wrote them?"
  - "Test economy: do `provision_test.go` and `failurereport_test.go` each hold one broad test with independent expected values, with no duplicated coverage?"
---

The decision record holds only the board entry, so the Goal's Idea bullets are the measuring stick.
