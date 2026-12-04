```yaml
lens: code-affected-set
outcome: reported
```

Task: lens code-affected-set, covering what the diff's changes force outside the lines they touch. I found no finding. My coverage is partial: I read the `cmd/lym`, root and `pattern` diffs and `areaengine` in full, and the diff pieces for `areacli`, `proc`, `reedengine`, `slackengine` and the other changed packages were not read.

**Per change, the set found, covered or not**
- **Declared `PATTERN-closed-area` add:** `PATTERN.md:62` carries the declared text verbatim, with no `(test)` marker and no background link, as declared. Covered.
- **Declared `PATTERN-child-processes` change:** `PATTERN.md` line text matches the declared text. The background gains the `EndListed` verb, the area relay as supervisor child, `lym area stop` through `EndProcess`, the scope-stop sentence and the supervisor-subreaper paragraph. All of D17's child-processes points land. Covered.
- **`PATTERN-config-layers`, `PATTERN-lym-files`, `PATTERN-cli-cobra` and `PATTERN-daemon-wakeups` backgrounds:**
  - The area-file sentence, the `lyma-<uid>-<h>` area-root bullet and the supervisor refresh-check entry (matching the `unboundedWaitFiles` addition in `cmd/lym/daemonwakeups_test.go`) are all present.
  - The `PATTERN-cli-cobra` import and `AreaSlackSetupCmd` deviations and the `attach-client` terminal exception are present.
  - The creel-socket sentence of `PATTERN-lym-files` and the `PATTERN-agent-addressing` change belong to the creel part per the record, so their absence is correct.
  - Covered.
- **New `lym area` module:**
  - Documentation:
    - `docs/overview.md` lines 422, 1042 and 1055 describe the verbs, and the glossary line at `internal/heddleengine/glossary.md:32` matches D16's wording.
    - The README adds the claims, the non-claims and the host-side rules.
    - Covered.
  - Wiring and tests:
    - The help module list in `cmd/lym/main.go` gains `area`.
    - `cmd/lym/sandbox_coverage_test.go` excludes `area` with a reason.
    - `prerunseams_test.go` requires the new seam installs.
    - `main_test.go` sets the root context that the new first step needs.
    - Covered.
- **Pre-run reorder (area check first, logger and notifier steps skipped under an area hub):** the `exitsweep.go` guard, the `seedStencils` skip and the `testing.Testing()` sink handling are consistent with D7. Covered.
- **`reedengine/lifecycle.go` ratchet:** lowered from 1357 to 1299 in `cmd/lym/filelength_test.go`, as the plan's shared decision requires. I did not check the actual line count of the file. Not verified.
- **Scope-name helpers (`kindOfScope`, `madeScopeName`, removal of `kindAndPID`):** only `area.go` and `capadmission.go` use them in what I read, and `IsScopeOf` behaviour is unchanged. Covered.

**Commit messages**
- Subjects and bodies carry no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and no claims of agreement or improvement.
- The `4ab0f8a67` message says the memory-cap tests "take the cap and GOMAXPROCS settings already on main". This is a test-setting merge note and I treat it as no finding.

**Tool calls**
1. `Bash` ran `ls pattern`, then greps of `docs/overview.md`, the glossary and `PATTERN-closed-area`. My context did not hold `docs/overview.md`, the glossary diff or whether a `pattern/` background for `closed-area` exists. None is declared, and none exists.

No throwaway repositories created.
