```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. I checked what the diff's one change (a doc comment on `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests`) forces outside the lines it touches.

**Change 1: added lines in the doc comment of `TestFarmRunOfADotnetFixtureUnderUmask077PassesItsTests`, `internal/gatecli/farmdotnetumask_integration_linux_test.go:18-23`**

The change alters no signature, output, key, message, file shape or behaviour. It is prose only. What reads or describes its subject:
- **Other references to the test or to "separate run user":** none outside this file in tracked `.md`, `.go` or `.yaml` files. Covered; nothing is left stale.
- **The root-mode code the comment describes:** `createRunUser` with `useradd` (`internal/farmserve/launch_linux.go:68-78`), the Lchown hand-over (`internal/farmserve/ramroot.go:191`, `internal/farmserve/dependencies.go:171`), and `prepareInstallDirs` (`internal/farmserve/serve.go:434`). The diff leaves all of it unchanged, and the comment agrees with it. Covered.
- **`lymbin.StartFarm` single-uid mapping** (`internal/testkit/lymbin/farm_linux.go:38-40`): the comment's claim matches. Covered.
- **The two tests the comment calls the coverage below the farm:** they exist at `internal/farmserve/toolchainmode_linux_test.go:23` (tier0) and `internal/farmserve/rootprep_linux_test.go:71` (tier1). Both pin the toolchain store's and the install directory's modes. Covered.
- **PATTERN rules:** `PATTERN-test-isolation`'s line that a test starts a farm only through `lymbin.StartFarm` (`pattern/PATTERN-test-isolation.md:196`) is untouched and still true. `PATTERN-gate-farm` is not affected. No PATTERN change is declared, and none is needed. Covered.
- **Stencil wording:** the diff changes no stencil. Not applicable.
- **Commit messages and departures:** `db29f74cb` and `eb5ee3254` carry no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed: there is no departure, no loosened check, and the task fixes no bug. Covered.

**Findings:** none.

Tool calls:
1. One grep for docs or code naming the test or "separate run user", with the PATTERN background lines on root, run user and `StartFarm`, plus the range's commit trailers. My context had not yet searched for references outside the target, and did not hold the pattern background files or the trailers.

I created no throwaway repositories.
