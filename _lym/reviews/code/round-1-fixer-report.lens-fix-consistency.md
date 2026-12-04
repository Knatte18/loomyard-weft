```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the change set for F2, F3, F5, F6 and F7.

1. LOW — `internal/gatecli/farmdoc.go:115-116`, the unchanged twin of the F5 rewrite in `docs/gate-farm.md:143-145`. The package doc still says the upkeep checks "run here only while no farm is up". F5 removed that "only" claim from `docs/gate-farm.md`, which now also names the call's own `--host`, a bar, and a failed farm attempt. The code keeps an upkeep run local on `farmBar`'s cases and on `runFarm`'s reruns.

2. LOW — `_lym/landing/summary.md:5`, the same claim in the change description the fixer edited: "on the hub's machine only while no farm is up". It disagrees with the new `docs/gate-farm.md:144-145` for the same reason.

3. LOW — `internal/gatecli/farmroute.go:160-161`, beside the fixed comment at line 125. The comment now says the override is an upkeep call with no `--host`. The bar message still says `only the call's own --host farm or the "upkeep" gate key overrides`. An upkeep call with `--host auto` gets that bar, because `upkeepOnFarm` needs `host == ""`, so the message tells it that its own gate key overrides the bar. `farmroute_test.go:68-74` pins the string, so a reword moves those rows too.

4. LOW — `_lym/landing/summary.md:16` and `:20`, twins of the qualifier added at `farmdoc.go:125`, `farmdoc.go:154` and `farmroute.go:305`. "an upkeep call prints why a barred tier run stays" and "On an upkeep call the pass stands on the farm" still omit "with no `--host`". With `--host farm`, an upkeep pass with such skips is rerun locally (`toolSkipsStand` is `upkeepOnFarm(request)`).

Tool calls:
- Grep for host-placement statements across `internal`, `contracts` and `docs`: my context held only the files the review named.
- Grep for missing-program and `farm: false` statements and the `--host` flag help, plus `git diff HEAD~3` and `git status`: my context lacked the other sites and the combined committed diff.

No throwaway repositories created.
