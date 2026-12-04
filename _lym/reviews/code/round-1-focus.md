---
round: 1
focus:
  - "internal/farmserve serve.go and provision.go: trace every path that reaches the installer or reads Options.AptGet when the program is empty (provision, remembered packages across redials and updates, any other install caller) and every setter of Options.NonRoot; settle whether each behaves correctly with no package tool, and whether any non-test use of the non-root mode changes behaviour"
  - "internal/farmserve provision.go, the no-package-tool branch of machine.provision: compare what it records, reports and leaves undone with the install-success and nothing-to-install paths; settle whether the hub, later provisions and later runs read a correct state from a farm that lacks packages"
  - "internal/gatecli .NET fixture tests: read the subtests of TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks and the umask and root-mode tests against the new non-root rule; settle by the code whether each can now reach the farm and meet its assertions on a machine that lacks libicu-dev, including the subtest that expects a missing package to fail the run"
  - "farmRig.awaitProvisioned in farmdotnet_integration_linux_test.go: read what farmlisten writes into the state's Down and Provisioned fields and when; settle whether a transient, stale or unrelated state can fail or pass the wait wrongly, whether a refusal can arise that the wait misses, and whether other fixture tests that provision a farm can still learn of a refusal only through a command timeout, as the board entry rules out"
  - "TestRun subtest ANonRootServerWithNoPackageToolProvisionsWithoutInstalling and the changed provisions helper in serve_test.go: settle whether the subtest depends on the host (apt-get, PATH, dpkg recording, user id), fails on the base as claimed, and can end without hanging or racing when the Provision fails"
  - "_lym/landing/summary.md, the package docs, cmd/lymfarm's doc comment and the commit messages: check each behaviour claim against the code, and judge the Merge danger door and blast radius"
---

Seed focus from the diff over the review range; no round has been judged yet.
