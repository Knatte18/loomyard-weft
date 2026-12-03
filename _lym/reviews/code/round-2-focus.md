---
round: 2
focus:
  - "docs/research/farm-dotnet-live-trial.md, the yaml preamble's outcome, and the farm-dotnet-live-trial entry's Outcome in docs/research/README.md: do both state what the code now does about dotnet not starting on the farm (a farm server umask of 077 leaving the kept toolchain closed to the run user) and what is still open, do they match each other, and do they satisfy PATTERN-research-preamble without naming the tooling that wrote the change?"
  - "internal/farmserve/provision.go, openToEveryUser: for each entry kind the walk can meet in a kept or sent distribution, symlinks and dangling symlinks included, can it change a file outside the distribution or fail the walk, and does its doc comment match?"
  - "internal/farmserve/provision.go, storeToolchain's branch for a version already kept, and its caller provision: when the kept copy cannot be opened, what happens to the kept copy and to the sent one, can a failure leave the farm reporting a version held that no run can use, and is any refusal's way forward true?"
  - "internal/farmserve/doc.go, the toolchain paragraph: does it match the modes and repairs done on a sent distribution, on a send of a version already kept (internal/farmserve/provision.go) and at a root-mode start (internal/farmserve/serve.go)?"
  - "The board entry asks for a tier2 test that runs a .NET tier through a farm server; the diff adds the tier0 TestStoreToolchainOpensTheDistributionToEveryUserUnderAnyUmask and extends the tier1 TestPrepareInstallDirsKeepsTheInstallDirectoryToRootAndOpensTheBinary: does an Added after Discussion entry in _lym/discussion/decision-record.md now settle the tier2 request, and does the change description's account of the test coverage hold against the diff?"
---

The entries cover the open points of the diff: the study's outcome text, the toolchain mode repair and its docs, and the test coverage the board entry asks for.
