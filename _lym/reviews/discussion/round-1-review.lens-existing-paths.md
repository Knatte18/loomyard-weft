```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced the state, files and invariants D2 to D8 change through the code that already runs.

**Paths traced, per decision**

- D2 `planglyph`: the callers of `Delta` that branch on `ErrQuarryUnavailable`. These are `internal/loomcli/validate.go:312`, `internal/webstercli/validate.go:239`, `internal/websterengine/runlevel.go:629`, `internal/runplan/postbatch.go:364` and `internal/runplan/conflict.go:61`. **Survives**: D2 states the precedence and the wrapping.
- D2 `planglyph`: `EncloseAt` reads the same `quarryGit.failure` (`internal/planglyph/repo.go:205`) and its precedence is the same. D2 names only `Delta`'s answer. **Survives** whether `EncloseAt` keeps its inline check or calls the function, because the classification of the git run (`internal/planglyph/repo.go:80`) feeds both.
- D2 `burlerengine`: `concludeReview` (`internal/burlerengine/review.go:275`) and `concludeFix` (`internal/burlerengine/fix.go:350`). `Review`, `Fix`, `ResumeReview` and `ResumeFix` all reach them. **Breaks unless the extraction keeps an order the record does not state** (finding 2).
- D2 `loomcli` to `loomcore`: the ratchet entries in `cmd/lym/filelength_test.go`. **Survives**: D2 lowers the entries.
- D3 `burlerengine`: the `TestMain` branch on `ExpireParentAskAnchorEnv` and the global `claudeengine.LymBinary` stub (`internal/burlerengine/testmain_test.go:44-51`). **Survives**: D3 keeps the branch.
- D4 `builderCallCap`: `scankit.RequireFixtureBuilderCap` counts every `_test.go` file of the package, a support file included (`internal/testkit/scankit/buildercalls.go:79-91`), and fails only when the total is above the cap. **Survives**: the rig support file's calls are counted, and a cap equal to the count fails on one more.
- D5 `testdata/glyphchain`: `glyphchain_helper_test.go:314` copies the whole fixture for the `tier0` tests in `glyphchain_test.go`, `glyphchain_python_test.go` and `glyphchain_typescript_test.go`. **Breaks** (finding 1).
- D5 kept guards: `fixtureprocesses_integration_linux_test.go` covers fixture cleanup and is keyed on no test name. **Survives.**
- D6 gate measurement: the test-cache path (`internal/gatecli/counters.go:385-390`) and the `--no-carry` path of `lym gate test`. **Breaks**: a call can measure nothing (finding 3).
- D8 guards keyed on a test file: in `cmd/lym` and the kept guards, only `cmd/lym/tiersleep_test.go:21` holds one. **Survives**: D8 covers it.

**Findings**

1. **MEDIUM, design.** Location: `_lym/discussion/decision-record.md`, D5, the deleted-helpers bullet.
   D5 deletes a `testdata/glyphchain` subdirectory "once no leg of D4 reads it", but D4 lists only `planglyph`'s `tier1` flows, while the `tier0` tests that stay also read the whole fixture.
   Evidence: `internal/planglyph/glyphchain_helper_test.go:314` copies the whole `testdata/glyphchain` tree. The `tier0` shape table in `internal/planglyph/glyphchain_test.go` (lines 775-1038, which import `example.com/glyphchain/{callees,other,dirname,parted,nested}`) depends on it, and so do the python and typescript glyphchain tests.
   Fix: delete a subdirectory only once no kept test of the package reads it.

2. **MEDIUM, design.** Location: `_lym/discussion/decision-record.md`, D2, the `burlerengine` bullet.
   D2 calls burler's mapping "a pure function over those values". Today that mapping is interleaved with I/O and has an order of precedence the record does not state:
   - `ErrSeatNotStopped` comes before not-started.
   - `ErrSetupScreen` is excluded from not-started.
   - `ErrRequirementsUnmet` is a twill refusal only when `FixFan` is set.
   - In `concludeFix`, the fork audit comes before the gate-failed return ("A fork violation is returned as an error whether or not the gate passed").
   - In `concludeReview`, `keepAssistReports` runs before the not-done return, and `acceptReview` or `acceptedReview` run last.

   Unlike `planglyph`'s bullet, D2 names none of this for the extraction to keep, and no acceptance criterion holds a row for it.
   Evidence: `internal/burlerengine/review.go:276-317` and `internal/burlerengine/fix.go:340-392`.
   Fix: state the precedence the function must keep, and add matching rows to the D2 criterion.

3. **MEDIUM, design.** Location: `_lym/discussion/decision-record.md`, D6, and the D6 acceptance criterion.
   The before and after costs come from "the run's own whole-package `tier1` gate call", read as the `package_costs` entry whose `measured` time and host match that call. Two existing paths make such a call measure nothing:
   - A carried tier runs no test. `lym gate test --no-carry` exists to "run every tier of the call even where its last green run covers the unchanged tree".
   - A package the Go test cache answers stays unmeasured (`internal/gatecli/counters.go:385-390`: "A package whose output since its latest start event said `(cached)` adds no time and stays unmeasured").

   Either way no entry matches the call, and the record names neither path nor a way past them. The after call is the most likely to be carried, since a batch gate may already have passed the same tree.
   Fix: have the call run with `--no-carry` and with the test cache off. As evidence the call reached the tests, require a non-zero `processes` figure for each package with `tier1` tests, or the call's own log line.

**Tool calls**

1. A grep of `cmd/lym` and the kept guards for allowlist entries keyed on the six packages' test files: the reading named only `tiersleep_test.go`.
2. A grep for readers of `glyphchain` and `planglyph/testdata`, plus the head of `fixtureprocesses_integration_linux_test.go`: I needed every reader of the fixture D5 deletes from.
3. A grep of `internal/burlerengine/resume.go` and `testmain_test.go` for the resume path and the `TestMain` branch: the reading lacked both.
4. A grep of the gate code for how a cached or carried run records cost: the reading did not show whether such a run writes `package_costs`.
5. A grep of `gate.yaml` for `-count` or `GOFLAGS`, plus `internal/gatecli/counters.go:380-395`, to see whether the gate turns the test cache off. `gate.yaml` was not found at the paths I tried, so that point is unsettled.

I created no throwaway repository.
