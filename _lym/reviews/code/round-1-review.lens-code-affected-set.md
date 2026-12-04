```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, find every caller, test, doc and rule that reads or describes it, and report any the diff leaves wrong.

**Per change, the set I found:**

1. **`coreDumpsOffPrelude` changed from `ulimit -c 0; ` to `ulimit -S -c 0; `** (`internal/gaterun/child_unix.go:28`)
   - Used by `NewShellChild` (`child_unix.go:34`). That has two callers: `internal/gaterun/command.go:98` and `internal/gatecli/build.go:49`. Neither is tied to the prelude's text. Covered.
   - `internal/gaterun/child_windows.go:22` takes no prelude and is unaffected. Covered.
   - Tests of the prelude's text and effect: `TestTierAndBuildShellsRunAtLowPriorityWithCoreDumpsOff` (`internal/gatecli/tierrun_spawn_test.go:357-361`) was updated to the new string and now also checks the soft and hard limits. Covered.
   - The tier commands the farm runs: under the run's seccomp filter, a setrlimit of RLIMIT_CORE is skipped and returns 0 (`internal/farmserve/sandbox_filter_linux.go:34-35,78`). A prelude that sets only the soft limit behaves the same there as the old one. Covered.
   - Other places that build or match the old string (grep across all tracked text):
     - `internal/farmserve/runner_integration_linux_test.go:291` builds its own `ulimit -c 0` command line, to test that a run's command cannot change the limit. It is independent of the prelude and still correct.
     - `internal/farmserve/doc.go:228` gives `ulimit -c 0` as an example of a command a run may issue. Still correct.
     - `docs/research/gate/septim-farm-study.md:233` is a dated research report and not in scope.
     - Covered.

2. **The behaviour: a gate shell no longer lowers the hard limit to 0.** I read everything that describes a hard limit of 0 coming from the shell:
   - `cmd/lymfarm/main.go:7`: "such as the 0 of a `ulimit -c 0` shell".
   - `internal/gatecli/farmdotnetrootmode_integration_linux_test.go:41-52,62`: `skipUnderHardCoreLimitBelowOne`, whose skip message says "it is 0 in a shell that ran `ulimit -c 0`".
   - `internal/farmserve/runner_integration_linux_test.go:308-314` and `internal/farmserve/ramroot_integration_linux_test.go:166-172`: "A shell that ran `ulimit -c 0` may have handed this test a hard limit of 0".
   - `internal/farmserve/doc.go:74` and `internal/farmserve/launch.go:56`: a hard limit below 1 stops the server except in the non-root mode.

   Each describes `ulimit -c 0` as a shell command in general and never says the gate runs it, so each stays true. The skips still guard a real case: a caller whose own hard limit is 0. Covered, none left wrong.

3. **`LimitCoreDumps` and its pipe-helper guard** (`internal/farmserve/sandbox_linux.go:21-33`, called from `cmd/lymfarm/main.go:151` and `internal/farmserve/namespace_linux.go:180`)
   - The diff does not touch it. With the hard limit now above 0, its `Setrlimit(1,1)` only lowers the hard limit and needs no privilege, so the EPERM fallback is never reached.
   - Its doc (`sandbox_linux.go:16-20`, `main.go:6-7`) still matches. Covered.

4. **`internal/gaterun/doc.go:52-54` and `internal/gatecli/doc.go:855-859`**: both package docs now describe the soft-only prelude. I found no other doc, stencil or spec in the repository that describes the gate shell's core limit. Covered.

5. **Repository rules, declared PATTERN changes, commit trailers**
   - No PATTERN.md entry or `pattern/` background file mentions the core limit or ulimit.
   - The directive declares no PATTERN changes, so there is nothing to check as landed.
   - The one commit carries a `Root-Cause:` trailer and no `Pattern-Departure:`, so nothing needs a departure check here. The `Root-Cause:` trailer itself is for the rubric's root-cause check, which another lens or the handler owns.
   - No stencil is changed.
   - Covered.

**Findings:** none.

**Throwaway repositories created:** none.

**Tool calls:**
1. A grep across every text file in the repository for ulimit and core-limit wording, because the manifest's grep covered only `.go`, `.md` and `.yaml` and could miss stencils or specs.
2. A grep for wording about hard core limits and gate shells, plus PATTERN.md and the gate and test `pattern/` files, because the manifest had not read the PATTERN background files for core-limit mentions.
3. A grep for callers of `NewShellChild` and `coreDumpsOffPrelude`, because the manifest named the constructor but not its callers.
