```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: check what the diff's changes force outside the lines it touches. I found no defect in this lens.

**Each change and the code, docs and rules it affects:**

- **`farmcore.AttemptEndOf`, `AttemptFacts` and `AttemptEnd`** (new): covered.
  - The one caller is `internal/gatecli/farmattempt.go:626`.
  - The package doc `internal/farmcore/doc.go` is updated.
  - `docs/overview.md:325` and `pattern/PATTERN-leaf-packages.md:191-193`, the `internal/farmcore` section, are both updated.
  - The `PATTERN-leaf-packages` index line in `PATTERN.md:17` names no farmcore decisions, so it needs no change.
  - No stencil or spec names the switch.
- **`runFarmAttempt`'s no-verdict lines**: the text of each line is unchanged, so nothing that reads them needs a change.
  - The rerun line "had no verdict on the farm" is still asserted at `farmroute_test.go:216` and `farmrun_integration_linux_test.go:1038`.
  - The "no JUnit XML file" line and the farm "could not run it" line are no longer asserted by any gatecli test. This is a test-coverage question for code-tests.
- **`shrinkRAMRoot` and `shrinkRAMRootSource` removed**: covered.
  - Nothing references either one any more.
  - Their only caller, the "low free space" row in `farmroute_integration_linux_test.go`, is removed in the same diff.
  - The farm's own free-space flag is still asserted in `internal/farmserve/runsession_integration_linux_test.go:522`.
  - The imports they used are dropped.
- **`farmRig.serverUmask`** (new field): covered.
  - Every server a rig starts goes through `farmRig.startServer` (`farmrun_integration_linux_test.go:301,310,516,519`), so the field comment's "the rig's farm servers" is accurate.
  - The other `lymbin.StartFarm` call sites (`farm_integration_linux_test.go:283`, `pair_integration_linux_test.go:130,413`) are not rig servers and don't read the field.
  - Starting through `/bin/sh` still goes through `lymbin.StartFarm`, as `PATTERN-test-isolation` requires.
- **The umask test is now parallel and no longer sets the process umask**: covered.
  - Its doc comment and file header are updated.
  - No pattern or doc said that test runs alone or serially.
  - `docs/research/farm-build-store-timing.md:63` names the test in a measurement table, which is exempt.
  - `internal/farmserve/toolchainmode_linux_test.go:25` keeps its own process-wide umask. It is a separate package and not touched.
- **`dotnetFarmRig.gate` now returns a zero record when the hub holds none**: covered.
  - The comment at `farmdotnet_integration_linux_test.go:166` is updated.
  - The callers are the subtests of `TestFarmRunOfADotnetFixtureGetsOnlyThePackagesItLacks` and the umask test, and both read it correctly.
- **Subtest renamed from `...MatchesTheLocalRun` to `...PassesBothTests`, and the file header changed**: covered. Nothing references the old name.
- **Research study preamble and index entry**: covered, following `PATTERN-research-preamble`. Both were updated in the same change, `status` stays `open`, and the index outcome opens with "open". The fields are unchanged.
- **Declared PATTERN changes**: the directive declares none, so there was nothing to check.
- **Commit messages**: the range carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, so no trailer names an unknown entry.
  - The dropped local-comparison assertions in the .NET test have no `Loosened-Check:` trailer. That belongs to the loosened-checks judgment, which code-tests or the handler owns; I raise no finding on it here.

**Findings:** none.

**Rejected on my own reading:** `/bin/sh` is a literal path at `farmrun_integration_linux_test.go:545`. It sits in test-only code and is not a hub path that can go stale, so `PATTERN-code-conventions` doesn't apply.

**Tool calls:**
1. Grepped the repo for the removed and renamed symbols and for the umask and low-free-space wording, to find references the manifest didn't hold.
2. Grepped `pattern/`, `PATTERN.md` and `docs/` for affected wording and for farmcore's `PATTERN-leaf-packages` text, to check the rule docs beyond the diff.
3. Grepped the gatecli tests for farm server start sites, to check that `serverUmask` reaches every server a rig starts.

I created no throwaway repositories.
