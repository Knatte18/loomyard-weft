---
verdict: APPROVED
---

The diff adds six doc-comment lines to `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests` in `internal/gatecli/farmdotnetumask_integration_linux_test.go` and changes no code.
All four lenses and the handler's holistic review returned no findings.

Each focus question was driven to a verdict:

- The comment's claims hold against the code.
  `createRunUser` runs `useradd` (`internal/farmserve/launch_linux.go:70`).
  The run's files are handed to the run user through `Lchown` (`internal/farmserve/ramroot.go:191`, `internal/farmserve/dependencies.go:171`).
  Root mode sets the install and toolchain directories' modes (`internal/farmserve/serve.go:434`).
  `lymbin.StartFarm` maps the test's own uid and gid with `Size: 1` (`internal/testkit/lymbin/farm_linux.go:39-40`).
- The closing coverage claim holds.
  Tier0 `TestStoreToolchainOpensTheDistributionToEveryUserUnderAnyUmask` (`internal/farmserve/toolchainmode_linux_test.go:23`) pins the distribution's modes under umask 077, for a new version and for a kept copy with closed modes.
  Tier1 `TestPrepareInstallDirsKeepsTheInstallDirectoryToRootAndOpensTheBinary` (`internal/farmserve/rootprep_linux_test.go:71`) pins the install directory at 0700 and the binary and kept distribution at 0755.
- Scope matches the added entry.
  The diff adds no root-mode test and changes nothing in lymbin or PATTERN, and the comment states the entry's finding: no tier can start a farm with a separate run user.
  It gives the reasons in structural form, not as this host's accounts: no lymfarm-run user, and sudo needing a password.
  The change description names that choice, and the entry's decision is carried in full.
- The change description's claims match the diff.
  The `two-way` door fits a change to one comment, with no format, config, data or outward push touched, and `comment` covers the blast radius.
  The comment's "tier" is the repository's own subject, so it is no tooling name.

## Rejected

None.
