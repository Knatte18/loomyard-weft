```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each changed symbol or behaviour, find what reads, calls, asserts or describes it, and flag any of those the diff leaves wrong.

**Affected set per change**

1. **`main` now calls `runRedundancyCapped` instead of `runRedundancy`** (`cmd/testtiming/main.go:178`).
   - Callers of `runRedundancy`: only `runRedundancyCapped` now (`redundancy.go:227`). Covered.
   - Package doc of `cmd/testtiming` (`main.go:73-81`): updated at lines 75-78. Line 81 still says "the parent's memory grows with covered blocks". "The parent" now means the capped restart, not the process the user started. NIT.
   - `PATTERN-test-speed.md:322-323` (one gate slot per mode; `-redundancy` runs each test alone): still true, because the capped restart takes the slot through `withGateSlot`. Covered.
   - `PATTERN-lym-files.md:122-123` (the machine-wide redundancy lock): still true, because the capped restart holds `holdRedundancyLock`. Covered.
   - `docs/benchmarks/*`, `docs/overview.md:483`, `internal/testcover/doc.go:15`: none describes how the parent process runs. Not affected.
2. **`runRedundancyCapped`, `cappedRedundancyCommand` and `redundancyCappedEnv` are new.**
   - Tests: `TestCappedRedundancyCommand` (`redundancy_test.go`) reaches `cappedRedundancyCommand` only. No caller beyond `main`.
   - Env-var namespace: `resources.go:65` `leftoverMarkerEnv = "LYM_TESTTIMING_PACKAGE"` is a different name, so no clash. `PATTERN-code-conventions` asks for one named constant, and it is one. Covered.
   - `PATTERN-child-processes`, spawn half (logged spawn, logged end, starter waits): `redundancy.go:229-231` logs both and waits through `proc.RunMemoryCapped`. Covered.
   - `PATTERN-child-processes`, reap rule (`pattern/PATTERN-child-processes.md:71`: "a process that re-execs itself calls `proc.ReapInheritedChildren` before it starts a child"):
     - On a scope host the capped restart is the image `scopeStartScript` execs into (`internal/proc/memorycap_linux.go:94`).
     - Before that exec, the shell forked the holder subshell, so the restart inherits a child it never waits on. `internal/proc/reap.go:18-22` describes exactly this case.
     - Neither `runRedundancyCapped` nor `runRedundancy` calls `ReapInheritedChildren`.
     - The rule's wording targets a process that re-execs itself, which testtiming does not do directly. The effect is one zombie that lasts as long as the restart, the same as for every capped test binary. NIT; arguable.
3. **Allowlist entry for `cmd/testtiming/redundancy.go` removed** (`cmd/lym/spawnobservability_test.go`).
   - Forced by change 2: `redundancy.go` now imports `internal/logger` (`redundancy.go:16`), so it no longer needs an exemption. The diff covers this.
   - The other `cmd/testtiming` entries (`main.go`, `resources.go`) are unaffected.
   - Whether `TestSpawnObservability_ProductionSpawnsAreLogged` was run belongs to the "Changed tests left unrun" check, which is outside this lens.
4. **Commit messages and departures.**
   - `e91e6ecc` carries `Root-Cause:` and no `Pattern-Departure:` or `Loosened-Check:` trailer is needed. `6d09235e` carries no trailer and needs none.
   - In `e91e6ecc`, the claim "the outer one waits on it and reports a kill at the cap" is a correctness question for the correctness lens.
5. **Declared PATTERN changes:** the directive declares none, and the diff edits no `PATTERN.md` or `pattern/` file. Nothing to raise.
6. **Stencil wording:** the diff changes no stencil. Not applicable.

**Findings**

- **NIT, consistency.** `cmd/testtiming/main.go:81`: "so the parent's memory grows with covered blocks" now names an ambiguous process. Since this diff, the user's process is the outer waiter and the memory growth is in the capped restart. Evidence: `main.go:75-81` and `redundancy.go:225-227`.
- **NIT, design.** `cmd/testtiming/redundancy.go:220-228`: on a scope host the capped restart starts children without calling `proc.ReapInheritedChildren`, which `PATTERN-child-processes` asks of a process that re-execs itself. It inherits the holder subshell from the scope's shell, which exec'd into it. Evidence: `pattern/PATTERN-child-processes.md:71`, `internal/proc/memorycap_linux.go:94` and `internal/proc/reap.go:18-22`. This is arguable: testtiming does not exec itself, and every capped command in `proc` behaves this way.

No throwaway repository created.

Tool calls:
1. Read `pattern/PATTERN-child-processes.md:60-90`, grepped `ReapInheritedChildren`'s doc, and grepped docs/pattern for "redundancy". The manifest held only grep hits for that pattern file and no doc search.
2. Grepped the "redundancy" lines in the docs and pattern files found, and grepped uses of `LYM_TESTTIMING`. I needed to know which descriptions and env names touch the changed behaviour.
3. Grepped `resources.go` for `LYM_TESTTIMING`, read `PATTERN-test-speed.md:315-330`, and grepped `PATTERN-code-conventions` for env rules. I needed to check the env-name clash and the slot rule against the restart.
