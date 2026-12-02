```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to a goal point of the board entry.

**Decisions** (the board entry's `## Goal`; the record has no `Added after Discussion` entries):
- **G1:** Keep a live but loaded farm connected past the 15 s silence bound.
- **G2:** A call in the redial gap waits for the redial instead of falling back.
- **G3:** A farm host carries its own per-tier parallel settings, `-p` and `GOMAXPROCS`, beside its registration, defaulting to its thread count.
- **G4:** A new Septim measure is left out of scope.

**Per change:**
- **C1 — silence bound raised to one minute.** Covers `internal/farmwire/heartbeat.go`, the `DefaultTiming` subtest in `conn_test.go`, and the silence-bound lines in `farmlisten/doc.go`. Traces to G1.
- **C2 — the listener records the lost farm.** Covers `LostFarm`, `RedialGrace` and `State.Redialing` in `farmlisten/state.go`, the `hold`/`drop` changes in `accept.go`, the lost/redial lines in `farmlisten/doc.go`, and the `run_test.go` subtest. Traces to G2.
- **C3 — gate calls wait out the redial.** Covers `errFarmRedialing` and the `Farm()` case in `farmroute.go`, plus `farmAfterRedial`, `choiceEvery`, the ticker branch and the failed-grant retry in `farmchoice.go`. Also covers the redial paragraph in `gatecli/doc.go` and `TestFarmAfterRedial` in `farmchoice_test.go`. Traces to G2. The `execution.choicePeriod` field in `run.go` is forced by C3's test, under PATTERN-test-speed's "Time is injectable".
- **C4 — the farm names its thread count.** Covers `Hello.Threads` in `messages.go`, `Options.Threads` in `serve.go`, the Hello in `dial.go`, `cmd/lymfarm/main.go`, and `Farm.Threads` in `farmlisten` `greet`/`state.go`. Also covers the farmwire, farmserve and farmlisten doc lines, `pairing_test.go`, and the `run_test.go` Hello. Traces to G3, the default to the farm's thread count.
- **C5 — farm runs use the farm's count.** Covers `farmTierRun` and `goMaxProcsEnv` in `farmattempt.go`, `runFarm`'s `threads` parameter in `farmroute.go`, `placement.farmThreads` and `placed(grant, view)` in `farmchoice.go`, the `run.go` call site, and `TestFarmTierRun`. Traces to G3. The later commit `9a1568aa7`, which replaces `GOMAXPROCS` only where the tier's env sets it, refines C5 and stays within G3.
- **C6 — the `gate.farm.tier_parallel` key.** Covers `farmFile`, `decodeFarmTierParallel`, `ConfigOpenMaps`, `ConfigSpec` and `FarmConfig` in `gateslot/config.go`, plus `keynames.go`, `template.yaml`, `gateslot/doc.go` and the `config_test.go` rows. Traces to G3's per-tier settings, but only in part: see finding 1. The `TestRereadListenerConfig` template update in `gatecli/farm_test.go` is forced by C6.
- **C7 — docs.** `docs/gate-farm.md`'s new section and the `docs/overview.md` line are forced by C5 and C6.
- **Commit `3168ab62f`** (comment breaks and test updates) is forced by C4 and C6.
- No change in the diff traces to nothing, so there is no unrequested scope.

**Per decision:**
- **G1:** C1.
- **G2:** C2 and C3.
- **G3:** C4, C5 and C6. Only partly built (finding 1).
- **G4:** no change, as the entry asks.

**Findings:**

1. **MEDIUM · scope · `internal/gateslot/config.go:76-78`.** G3 is only partly built. The board entry asks that a farm host carry its own per-tier settings "beside its registration". The diff takes the farm's thread count from its Hello, but the per-tier override `gate.farm.tier_parallel` lives in the hub's gate config, keyed by tier name alone.
   - Its machine override is the hub machine's layer, not the farm host's.
   - So one map applies to whichever farm is held. A re-paired farm of another size inherits counts sized for the previous one.
   - Evidence: the board entry's G3 "Idea" paragraph; `gateslot/config.go:76-78` (`FarmConfig.TierParallel`, no farm key); `farmattempt.go:173` (lookup by `tierName(run.number)` only); `docs/gate-farm.md:29` (override via `lym config gate --layer machine` on the caller's side).
   - Fix: key the per-tier counts to the farm, either sent with the farm's registration or Hello, or keyed by farm machine in the hub's config. Alternatively, the parent records the hub-side map as an accepted correction.

2. **LOW · scope · `internal/gatecli/farmattempt.go:182-185`.** G3 asks that each tier's `-p` and `GOMAXPROCS` be set for the farm. When a tier's env sets no `GOMAXPROCS` and a `gate.farm.tier_parallel` entry names a count, only `{parallel}` takes that count. `GOMAXPROCS` stays Go's default, the farm's full thread count, so the per-tier entry does not bound `GOMAXPROCS` for such a tier.
   - The farm's thread-count default still holds for both values.
   - Evidence: `farmattempt.go:182-185` (`if _, set := tier.Env[goMaxProcsEnv]; set`); `docs/gate-farm.md:28`; commit `9a1568aa7`'s message.
   - Fix: when a `gate.farm.tier_parallel` entry is named, set `GOMAXPROCS` to its count even when the tier's env omits it, or state in the docs that the entry bounds `-p` alone.

Tool calls: none. No throwaway repository was created.
