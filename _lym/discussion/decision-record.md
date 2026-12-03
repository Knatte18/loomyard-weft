## Goal

```markdown
## Seen (2026-12-03, farm-dotnet-exec-denied)

`farm-dotnet-exec-denied` fixed `dotnet` not starting on the farm: the root-mode server's umask 077 left the kept toolchain closed to the separate run user.
Its board entry asked for a tier2 test that runs a .NET tier through a farm server, and the run built none:
every farm test in the gate runs a non-root server whose commands run as the server's own uid, where owner bits suffice, so no such test can show this fault.
The fix is covered by tier0 `TestStoreToolchainOpensTheDistributionToEveryUserUnderAnyUmask` and tier1 `TestPrepareInstallDirsKeepsTheInstallDirectoryToRootAndOpensTheBinary`.

## Idea

Add a test that starts a root-mode farm server with a separate run user and runs a .NET tier through it,
after checking which tier, if any, may run a root-mode farm on the gate host.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-03): No root-mode test in this run; the finding lands instead

Decision: The run adds no root-mode farm test. It lands a written finding that no gate tier can run a root-mode farm on the gate host: tiers run as uid 1000, sudo needs a password, no lymfarm-run user exists, and lymbin.StartFarm maps only the test's own uid. The existing tier0 and tier1 coverage stays. The user-namespace emulation through the host's subuid range and newuidmap/newgidmap is filed as a board note of its own.

Rationale: The emulation widens lymbin's os/exec exemption in PATTERN-test-isolation and may meet root-mode steps that fail inside a user namespace, which is larger and riskier than this light task. A task of its own weighs that change on its own.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
