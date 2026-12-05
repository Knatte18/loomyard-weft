```yaml
lens: fix-affected-set
outcome: reported
```

**F1 (language literals in farm code):** no findings. A grep of `internal/farmserve`, `internal/farmlisten` and `internal/gatecli` for `farmwire.LanguageGo`, `== "go"`, `== "dotnet"` and `LanguageDotnet` in non-test files finds only `internal/gatecli/farmroute.go:141`. That is the scoper-less fallback in `farmLanguage`, which the review did not name.

**F2, call sites:** no findings. `farmTable` and `langtable.Shipped()` no longer appear in any non-test file under `internal/gatecli`.

**F2, scoperless configs: MEDIUM.**
- **Changed text:** the `farmTable` removal in `internal/gatecli/farmroute.go`. The reviewer's "Unverified" fact — that no other test hands a scoperless config to `farmPrograms`, `runFarmListen`, `farmDependencies` or `runFarm` — does not hold.
- **Site:** `internal/gatecli/farmroute_integration_linux_test.go:326` builds an `execution` with `cfg: gateslot.Config{Farm: gateslot.FarmConfig{Enabled: ..., Listen: "127.0.0.1:1"}}`. That config has no `Scoper` and no `Languages`.
- **Why it breaks:** its header says each row drives a farm run through the fallback and rerun paths. `farmLanguage` still returns Go for an empty scoper, but `cfg.Languages` is now empty. `farmDependencies`, `runFarm` and `farmPrograms` therefore read a table with no `go` row.
- **Evidence:** the same failure appeared in tier0 for `farmchoice_test.go:209` and `:172`: `farmlisten: "go" is no language a farm runs`. The fixer fixed those two. The integration file is in the Linux-only integration tier, which the tier0 gate run did not cover.
- **Fix:** set `Scoper: "go", Languages: langtable.Shipped()` in that config, adding the `langtable` import if missing.

**Not a finding:** `farm_test.go:299` (`TestRereadListenerConfig`) and `farm_test.go:349` (`TestListenerDrainCause`) pass `Farm`-only configs to the config reread and the drain cause. Neither reaches the language table.

**Left unchecked:** F3, F4, F5 and F6 have no set premise.

**Throwaway repositories:** none created.

**Tool calls:**
1. One `Bash` call with three greps. They covered the F1 literals, the `farmTable` and `Shipped()` uses in `internal/gatecli`, and the scoperless `gateslot.Config{` literals in its tests. My context held none of those search results.
2. One `Bash` call (`grep` for the entry points and the `Languages` uses). It showed which test files call the farm entry points. My context had only the tier0 run's output.
3. One `Bash` call (`sed` and `grep`). It read `farmroute_integration_linux_test.go:320-346` and `farm_test.go:295-310` and `345-360`, to see what each scoperless config reaches. My context held neither file.
