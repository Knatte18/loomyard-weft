---
round: 2
focus:
  - "docs/research/farm-dotnet-live-trial.md preamble and its docs/research/README.md index entry: do both outcomes name what the diff now does for a .NET farm run (libunwind8 and libicu-dev installed, the gate report's last error line), as PATTERN-research-preamble requires?"
  - "internal/gatecli/failurereport.go `errorWord` and `lastErrorLine`: for a failed `dotnet test` log ending in MSBuild count lines such as `1 Error(s)`, does a silent farm run list the compiler error rather than the count line?"
  - "internal/farmserve/provision.go where the package list is built from the request's language: does any test drive a .NET Provision through the provision flow and assert the installed package list, so a revert to the request's own packages fails?"
  - "internal/gatecli and internal/farmserve docs touching the remembered-package list and `unparsed`: do they agree with connection.go's remembered list and with the silent-run error-line behaviour?"
---
