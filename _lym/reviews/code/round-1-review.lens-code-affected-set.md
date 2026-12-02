```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I traced what reads or asserts it outside the changed lines.

**Per change, the affected set, and whether it is covered**

1. **`farmwire.DefaultTiming` silence bound, 15 s → 1 min**
   - `conn_test.go`'s `DefaultTiming` subtest: updated, covered.
   - `farmwire/doc.go:25` names `Timing.Silence` with no value: covered.
   - The heartbeat entry in `pattern/PATTERN-daemon-wakeups.md` names only the 5 s heartbeat: covered.
   - Handshake bound `farmwire/conn.go:111`: reads `Silence`, so it also becomes 1 min. Acceptable, since it is the same peer-silence purpose.
   - `farmserve/serve.go:148`: the farm's default TCP dial timeout is `DefaultTiming().Silence`, and it is left changed. Finding 2.
   - `farmserve/probe.go:331` `SelfCheck`: in-memory pipe, so no effect.
   - `farmkit.go:68`: test listener timing, so no effect on behaviour that is pinned.
2. **`State.Lost`, `LostFarm`, `RedialGrace`, `Redialing`, and `drop`/`hold` writing `Lost`**
   - Readers: `farmroute.go` `Farm` (updated), `gatecli/farm.go` status and `pair.go` drain read (neither reads `Lost`), `farmkit`.
   - `DownReason` still says "no farm is connected" during the redial; the summary says this is meant.
   - `farmlisten/doc.go`: updated. `farmlisten/run_test.go`: updated.
   - Covered.
3. **`Hello.Threads`, `Farm.Threads`, `Options.Threads`, `lymfarm` filling `runtime.NumCPU()`**
   - `pairing_test.go`'s pinned field list: updated.
   - The listener's `greet`: updated.
   - `farmserve/serve_test.go:325`: compares the whole Hello against a `want` with no `Threads`. The test's options set none, so it still passes, but the field the farm sends is pinned by no test there (the code-tests lens owns this).
   - The listener decodes the Hello with plain `json.Unmarshal`, so an older end tolerates the new field.
   - `farmwire`, `farmserve` and `farmlisten` doc.go files: updated.
   - Covered.
4. **`gate.farm.tier_parallel` key: `FarmTierParallelKey`, `ConfigOpenMaps`, a `Categories` entry as a machine key, template, decode**
   - Template line, `gateslot/doc.go`, `docs/gate-farm.md`, `docs/overview.md:1020`: updated. `config_test.go`: rows added. `gatecli/farm_test.go` template expectation: updated.
   - `overview.md:555` lists machine keys as examples, not exhaustively, so no finding there.
   - `internal/configreg/configreg_test.go:290-291` `wantMachineKeys` for gate: left wrong. Finding 1.
5. **`farmTierRun` and the `runFarm`/`placed`/`placement.farmThreads` signatures**
   - Callers: `runGreenAware` (`run.go:730`), and `placed` and its two call sites in `placeTier`. All updated, and the package compiles.
   - `farmRunRequest` reads `run.tier.Parallel` for `PrebuildParallel` and `renderTierEnv(run.tier)` for the env, so the farm tier reaches both.
   - `gatecli/doc.go` and `docs/gate-farm.md`: updated.
   - Covered.
6. **`placeTier` redial wait, `farmAfterRedial`, `choicePeriod`/`choiceEvery`, `errFarmRedialing`**
   - `gatecli/doc.go:460-464`: updated.
   - The `farmchoice.go` entry in `PATTERN-daemon-wakeups`: the new ticker sits in a file already on the declared list, and the wait is bounded by `RedialGrace`, under a minute, so it is outside the rule.
   - The `daemonwakeups_test.go` scan (a ticker in a listed file, no sub-second literal): covered.
7. **Commit messages and trailers**
   - `Root-Cause:` on fa8086b8a names the 15 s bound and the immediate fallback, both of which the diff removes: fine.
   - The `conn_test` change swaps one exact value for another and loosens no check, so no `Loosened-Check:` trailer is needed.
   - The directive declares no PATTERN changes, and the diff changes no stencil.

**Findings**

1. **BLOCKING** · class `consistency` · `internal/configreg/configreg_test.go:290-291`
   - Summary: Adding `FarmTierParallelKey: configengine.CategoryMachine` (`internal/gateslot/config.go:252`) changes gate's `configengine.MachineKeys` to `[farm.listen farm.tier_parallel slots tier_parallel]`. `TestModules_EveryTemplateKeyClassified/gate` still wants `[farm.listen slots tier_parallel]`, so the tier0 test fails.
   - Evidence: the handler's `lym gate test ./internal/configreg` run, failure at `configreg_test.go:309`. The test's own way forward is to add `"farm.tier_parallel"` to gate's `wantMachineKeys`.
2. **MEDIUM** · class `design` · `internal/farmserve/serve.go:148`, reached through `internal/farmwire/heartbeat.go:26`
   - Summary: The farm's default TCP dial timeout is `farmwire.DefaultTiming().Silence`, so raising the silence bound to a minute also raises the per-candidate dial timeout from 15 s to 60 s.
   - Why it matters: `dialer.pass` (`farmserve/dial.go`) dials candidates one after another. A black-holed candidate ahead of the live one now delays the farm's redial by up to 60 s per candidate. That is past `farmlisten.RedialGrace` (30 s, `farmlisten/state.go`), so a gate call that waits out the redial still falls back to this machine.
   - Neither the commit message, the summary nor `farmserve/doc.go` names this dial-timeout change.
   - Evidence: `serve.go:148`, `dial.go` `pass` loop, `state.go` `RedialGrace`.

Tool calls:
1. Grepped docs, pattern files and doc.go files for silence-bound wording and `gate.farm.listen` lists, to find prose that quotes the 15 s bound or lists the machine keys; my context held no such search.
2. Grepped fallback wording, `farmwire.Hello{` builders and `tier_parallel` in docs, to find Hello consumers and docs on the new key outside the diff.
3. Read `docs/gate-farm.md` headings and key mentions, and `farmserve/serve_test.go:315-345`, to check for a key list in the doc and the serve test's whole-Hello comparison; neither was in context.
4. Grepped for exhaustive machine-override lists and the farm state record's readers, to find readers of `State` and `Lost` beyond `farmroute.go`.

I created no throwaway repositories.
