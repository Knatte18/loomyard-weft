---
round: 1
focus:
  - "internal/farmserve/provision.go openToEveryUser: check which entry types the walk can meet in a distribution already kept on disk (symlinks or other non-regular entries, not only what a sent stream may carry), and what os.Chmod then changes, inside and outside the toolchain directory, as the server's user."
  - "Reachability of a kept distribution by the run user: trace every directory on the path from the filesystem root to the dotnet host in a root-mode farm, including ancestors of the language directories that a server under umask 077 may have created, and settle whether the new and the repaired cases both end with a host the run user can execute."
  - "internal/farmserve/serve.go prepareInstallDirs and storeToolchain's already-kept branch: settle failure handling and concurrency, namely a walk that fails partway, a repair running while a run uses or a send replaces the same distribution, and whether an error returned for a kept copy leaves the send in a sound state."
  - "The other trees the server or runner writes for the run user to read or execute (provisioned packages, dependency cache, unpacked tree, binaries): check whether any still depends on the server's umask, and whether the claim in _lym/landing/summary.md that the toolchain is the only such tree holds."
  - "Tests against the decision record's added entry on closed kept copies: settle whether internal/farmserve/toolchainmode_linux_test.go and the rootprep_linux_test.go additions would fail without each of the two repair paths, and whether the process-wide umask change is safe beside the package's other tests in every tier that runs them."
  - "_lym/landing/summary.md Merge danger and its other claims, including the statement about what TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks can and cannot show, against the diff and against the board entry's request for a tier2 test that runs a .NET tier through a farm server."
---

The change is small and confined to `internal/farmserve`, so round 1 should spend its effort on what surrounds the new walk rather than on the walk's happy path.
The decision record's added entry drops the timing and report update from scope.
