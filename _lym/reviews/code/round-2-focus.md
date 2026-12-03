---
round: 2
focus:
  - "Missing-package behaviour: the board entry's fourth assertion asks that a package missing from the hub's own cache fail the run, with a refusal that names the package and a way forward. Read the tree.Dependencies failure path in runFarmAttempt (internal/gatecli/farmattempt.go), runGreenAware (internal/gatecli/run.go), the APackageThisMachineLacksFailsTheRunNamingIt subtest in internal/gatecli/farmdotnet_integration_linux_test.go, the claim about this case in _lym/landing/summary.md, and the decision record's Added after Discussion entries. Settle whether the behaviour at HEAD, with any ruling on record, meets the entry."
  - "Run record: check where runFarmAttempt (internal/gatecli/farmattempt.go) fills SentDependencies against what sendTree writes and what the field's doc in internal/gateslot/runlog.go claims, on finished, lost, expired and cancelled attempts."
  - "Test strength in internal/gatecli/farmdotnet_integration_linux_test.go, in TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks: settle whether the missing-package subtest's assertions tie its failure to the missing package, and whether the farm-run subtest shows that packages.lock.json alone names the packages sent, given that internal/farmlisten/dependencies.go reads both the lock file and obj/project.assets.json."
  - "Descriptions: check internal/gatecli/testdata/nugetfeed/README.md against the contents of each .nupkg beside it, and the doc of dotnetPackageReferences in internal/gatecli/dotnetfixture_integration_test.go against every user of that constant."
---
