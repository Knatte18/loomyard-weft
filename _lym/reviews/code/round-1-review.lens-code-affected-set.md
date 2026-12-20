```yaml
lens: code-affected-set
outcome: reported
```

Task: review the diff through the code-affected-set lens, covering what it forces outside the lines it touches.

**Per change, the affected set I found and whether it is covered:**

1. **New registration `geometryHub` and its slug constants** (`internal/hubgeom/hubtemplate_integration_test.go`)
   - The `hubforge.Registration` contract in `internal/hubforge/template.go:79-99` is covered:
     - The Build calls no Cleanup, Setenv, TempDir, Chdir or skip. Its calls are `AddPairWith`, `lymcwd.Resolve`, `h.Topology.Add` and `CoalescePushBothAt`.
     - It pushes only pair branches, never the board, so the board-at-upstream-tip check holds.
     - It installs no seam.
     - The key `hubgeom-geometry` appears nowhere else in `internal/`.
   - `pattern/PATTERN-test-isolation.md` "Hub fixtures" is covered: a package-level registration copied with `CopyRegistered`, and no wrapper fixture type.
   - The sibling registrations in `fabriccli` and `beamcli` `hubtemplates_integration_test.go` are covered. They name no file convention this file breaks: other packages declare registrations in files with other names (`hubreconcile`, `landingshed`, `pairteardown`, `fabricengine`).
2. **Four deleted top-level tests and the two merged geometry steps**
   - These are `TestBeamModes_AnAccountReachingAnAbsentBeamIsNotRead`, `TestBeamModes_ARefusedHubCapIsNotRead`, `TestBeamModes_AFailedReadCostsItsOwnValue` and `TestTaskSettingChain_Errors`, plus the steps "webster parent name comes from the origin record" and "reed task worktree carries its slug…".
   - A search of the whole tree, `_lym`, `.lym` and `.scratch` excluded, finds no reference to any of these names in docs, `//testtiming:keep` lines, benchmark reports or fixtures. Covered.
   - The test-count rule in `pattern/PATTERN-test-speed.md` ("A package holds to its test count") is covered: top-level tests go from 34 to 30 and no new top-level test is added.
3. **`writeConfigFile` moved to the end of `tasksetting_integration_test.go`**
   - Its only caller in package `hubgeom_test` is `tasksetting_integration_test.go:134`.
   - The `writeConfigFile` in `configreg` and in `hubreconcile` belong to other packages and are unaffected. Covered.
4. **`TestSetAutonomy` now copies the hub before `boardkit.InstallReplay`**
   - This matches `PATTERN-test-isolation.md` ("A test that installs a process-global seam takes its copies before installing it").
   - `InstallReplay` is once-only and process-global (`internal/testkit/boardkit/boardkit.go:30-36`).
   - No other hubgeom test installs it. Covered.
5. **Fixtures changed in tests: the beam is now beam-marked and every pair is pushed**
   - Production readers of the origin beam mark: `buttons.go:60` `pairIsBeam`, `dobbygeom.go:293` and `engineworktree.go:78`. Readers of the origin's parent fields: `parentof.go:76`, `nearestlive.go:114`, `parent.go:38` and `beammodes.go:155`.
   - No test whose fixture changed asserts something the added mark or push changes in the opposite direction. `TestEngineWorktree`'s board-flag row uses `task-b`, which carries no mark. Covered.
6. **Docs naming `internal/hubgeom`**
   - `docs/benchmarks/test-package-cost-ranking.md`, `test-suite-timing.md`, `test-suite-prune-rest.md` and `fixture-copy.md` are measurement reports. The prose rule exempts these from going stale.
   - `docs/overview.md` and the `docs/research` files name no test this diff changes. Covered.
7. **Rubric checks this lens applies**
   - Commit messages and departures: f853c80 carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and the change needs none. No assertion that exists at the base is widened or removed: the webster assertions move into the merged step intact. Covered.
   - Declared PATTERN changes: the directive declares none, and the diff does not touch `PATTERN.md` or `pattern/`. Nothing to raise.
   - Stencil wording: the diff changes no stencil. Not applicable.

**Findings:** none.

No throwaway repositories created.

Tool calls:
1. Searched for the deleted test and step names, `writeConfigFile`, the `hubgeom-geometry` key and docs naming `internal/hubgeom`, since the manifest held no search of references outside the changed files.
