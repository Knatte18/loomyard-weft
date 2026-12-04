```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: I checked everything outside the touched lines that the diff's changes reach or that describes them.

**Per change, the set found:**

- **`requireNoStatusStrandAfter` gains an `env []string` parameter.** It is a closure local to `TestSmokeStatusStrandAcrossDriverSeeds`. All its callers are in `internal/loomcli/smoke_drivingsurface_test.go` (lines 155, 159, 228, 351, 355), and every one passes the scenario `env`. Covered.
- **New `scenarioEnv` closure.** It composes `skipWalkPush` (`smoke_helpers_test.go:55`) with `loggedInAccountEnv` (`smoke_helpers_test.go:69-76`). Neither helper is changed. The composition matches the existing pattern at `smoke_driverstrand_test.go:200` and `smoke_recordseedresume_test.go:99`. Covered.
- **Verbs now get the scenario `HOME` and `XDG_STATE_HOME` instead of the package ones.** `lymbin.runInto` (`internal/testkit/lymbin/lymbin.go:203-205`) appends `extraEnv` after `os.Environ()`, so the scenario values win. `pattern/PATTERN-test-isolation.md:75-77` says `tmuxkit.Main` points `XDG_STATE_HOME` at the run directory and that "a test that sets the variable itself wins". The new temp dirs sit under that same run directory (line 72), so no state-dir rule is broken. Covered.
- **Doc comment on `TestSmokeStatusStrandAcrossDriverSeeds` (lines 117-119).** No stencil, spec or rule document quotes it. The test is named in `docs/benchmarks/test-suite-timing.md:325`, `docs/benchmarks/test-redundancy.md:1461`, `docs/research/gate-cpu-study.md:320`, `docs/research/gate/septim-gate-bench.md:132`, `docs/research/gate/septim-farm-trial-2026-12-02.md:138` and `docs/research/gate/farm-tmux-rest-2026-12-02.md:26,83`. All of these are measurement reports, which the measurement-report exception exempts, and none describes the environment this diff changes. Covered.
- **File header of `smoke_drivingsurface_test.go` (lines 1-16).** It describes the strand properties under test, which this diff leaves unchanged. Covered.
- **Commit messages and departures.** The range carries no `Pattern-Departure:` trailer. Commit `a1663a66d` has a `Root-Cause:` trailer; judging it belongs to the handler and the code-correctness lens. No `Loosened-Check:` is needed: no assertion, tolerance or limit is widened, since `verbSmokeTimeout` and every check are unchanged. Covered.
- **Declared PATTERN changes.** The directive declares none, and the diff touches neither `PATTERN.md` nor `pattern/`. Nothing to land.
- **The repository's own rules.** The diff stays within `PATTERN-test-isolation`, because each scenario writes only under its own `t.TempDir`. It stays within `PATTERN-test-speed`: no new test and no tier change. It stays within `PATTERN-test-only-code`: the new closure lives in a `_test.go` file. Covered.

**Findings:** none.

**Tool calls:**
1. Grepped the repository for the test's name and file name, and grepped `pattern/PATTERN-test-isolation.md` for state, HOME and TempDir rules. My context had no list of docs or rules that cite the test.
2. Read `pattern/PATTERN-test-isolation.md:68-125`, the private temp directory and `XDG_STATE_HOME` rules. My context had not read that background file.

I created no throwaway repository.
