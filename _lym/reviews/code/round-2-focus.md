---
round: 2
focus:
  - "In a hub whose tier0 is of another language than the hub's (for example gate.scoper go, a Python tier0, a Go tier1), which run holds the packages that depend on the cards under each key? Look at ownPackageTiers in internal/gatecli/scope.go, OwnPackageTiers in internal/gatecore/guards.go and the line the card key prints about the batch key, and check that hubs of one language are unchanged."
  - "With two tiers of one language in different directories, each with its own build, and packages present in only one directory, does every build a tier needs still run in the red-first check? Look at ensurePackages, holdsPackages and linkPackages in internal/gatecli/redfirstcheckout.go, including which build keys and way forward a refusal names."
  - "Does the test over every language table row, checkOtherLanguagesBeside in internal/gatecli/scopekind_test.go run by TestKindRegistries_CoverEveryDeclaredKind, run each row's own scope derivation, so that a new row handing shares to another language's tier would fail it?"
  - "Which other readers still take tier0 as a stand-in for the hub's language? Look at the vet run over importers in planTierRuns in internal/gatecli/tiers.go, including its env, parallel and timeout_min."
  - "Do two declarations of one build command agree on env and timeout_min once the default dir is filled in? Look at checkBuildsAgree, CheckDirs and WithDefaultDir in internal/gateslot."
  - "Do the guides and comments still describe a single build per call, or say every tier has nothing to run without code of the hub's language? Look at docs/dotnet-hub.md, docs/gate-farm.md, docs/python-hub.md, docs/typescript-hub.md, docs/overview.md and the farmBuildStep comment in internal/gatecli/farmattempt.go."
---
