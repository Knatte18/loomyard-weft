```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change in the diff, find what reads, calls or asserts it, and flag any of those the diff leaves wrong.

**Per change, the set found:**

1. **`checkKeepWarmCap` floor and error text** (`command.go:244-249`). The error now prints `floor` instead of the `minKeepWarmCap` constant.
   - Readers: `ValidateKeepWarm` (`command.go:281,310`), launch (`claudeengine.go:244`), registry `CheckLoad` (`shuttleengines.go:93`), `KeepWarmCaps`, and `shuttleengines.KeepWarm` / `creelcli.BrokerDial`.
   - Tests: `prepare_test.go:153,312-316` and `shuttleengines_test.go:472`. They assert the key, the value and `lym config claude`, never the floor text, so they still hold for an unstamped build.
   - Key-name enforcement (`configreg/keynames_enforcement_test.go:103`): the message still renders keys through `keyName`. Covered.
2. **`KeepWarmFloorStamp`, `stampedKeepWarmFloor` and `keepWarmFloor`**.
   - The stamp string matches the module path (`go.mod`: `github.com/Knatte18/loomyard`), the package directory and the variable name.
   - Its one consumer is `smoke_broker_test.go:143`.
   - The repository's other `-X` stamp, `buildinfo.Channel`, has a drift guard (`tools/deploy/main_test.go:198` `TestLdflagsPath_MatchesBuildinfoChannel`). This stamp has none. See finding 1.
   - `PATTERN-leaf-packages` gives `buildinfo` only `Channel` and its accessors. No rule says linker stamps go only through `buildinfo`, so a stamp in `claudeengine` breaks no listed rule.
   - `PATTERN-test-only-code`: `keepWarmFloor` is reached from `main` through `checkKeepWarmCap`. Covered.
3. **Smoke test cap and window** (`smoke_broker_test.go:52-56,143`).
   - The `lym` and daemon processes run the stamped binary: `hub.lym`, `startBuiltDaemon`, and the runners the daemon spawns through `selfexec.LymBinary` = `os.Executable`.
   - `hub.setConfig` runs in process through `configengine.Set`, which runs no `CheckLoad` (`set.go:63-205`), so the unstamped test binary accepts `5s`.
   - The in-pane helper (`runBrokerHelper` → `BrokerDial`, `brokerdial.go:34`) runs the unstamped test binary. Its resolve of the 5s cap fails, so it takes `DefaultAwaitCap` and logs a Warn. The test binary's logger stderr is `io.Discard` (`logger.go:10,131`), so `list()`'s JSON decode is unaffected. The helper's requests (list, end, replay) answer at once, so the different retry cap changes no assertion. Covered; no defect.
   - The test's step comments ("after its cap", "past its cap") name no 60s figure. Covered.
   - lymbin docs: the package doc's "builds `lym` at most once" holds, since creelcli calls only the stamped build. `PATTERN-test-isolation.md:195` says "at most once per test binary and per ldflags". Covered.
4. **Plan-review rubric bullet** (`loom-rubric-plan-review.md:88-92`).
   - The writer/reviewer symmetry note (line 182-184): the plan writer's stencils say nothing against setting config values, so the bullet conflicts with none of them.
   - The neighbouring "A step a task session is refused" bullet covers config writes by module, not by value, so the two don't overlap.
   - Covered.
5. **`doc.go`**, the `template.yaml` `keep_warm_cap` comment ("at least 60s") and `docs/overview.md:883`. All stay true for a shipped, unstamped build. `PATTERN-config-key-names`: the added prose names no key it doesn't spell in full. Covered.
6. **PATTERN background paragraph** (`PATTERN-daemon-wakeups.md:216-219`). It sits under the keep-warm Rule line, before "Held by review alone". The `PATTERN.md:68` index line still fits. This round's directive declares no PATTERN changes, so "Declared PATTERN changes landed" raises nothing. Covered.
7. **Commit messages** (`ce39e99`, `61263cd`). No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer is needed:
   - The `brokerCallWindow` change shrinks the window (180s to 45s), which tightens it.
   - The task is no bug fix in the rubric's sense.
   - The claim "waits out 5-second caps, where it waited out 60-second ones" matches the constants.
   - Covered.

**Findings:**

1. **LOW · consistency** · `internal/shuttleengine/claudeengine/command.go:217` (`KeepWarmFloorStamp`)
   - The linker stamp path is a hand-written string with no guard pinning it to `stampedKeepWarmFloor`.
   - The Go linker silently ignores `-X` for a symbol that doesn't exist. A rename of the package or variable would then show up only as a tier2 smoke failure saying the 5s cap is refused, not as a stale stamp.
   - The repository guards its other `-X` path with a test (`tools/deploy/main_test.go:198`, `TestLdflagsPath_MatchesBuildinfoChannel`).
   - Low because the broad smoke test still fails loudly on such a rename.
   - Evidence: `command.go:217-220`, `tools/deploy/main_test.go:198-209`.

No other member of the affected set is left wrong.

Tool calls:
1. Grep for floor and `keep_warm_cap` mentions in tests and docs, and the `PATTERN.md` index line, to find assertions on the changed message that my context lacked.
2. Grep for other `lymbin.Build` calls in creelcli and ldflags rules in `pattern/`, to check the build-once claims.
3. Read the `buildinfo` package and list the files using `-X`, to find the repository's existing stamp convention.
4. Read `PATTERN-leaf-packages`' `buildinfo` section and `tools/deploy`'s ldflags, to check whether stamps are confined to `buildinfo` and how they are guarded.

No throwaway repositories created.
