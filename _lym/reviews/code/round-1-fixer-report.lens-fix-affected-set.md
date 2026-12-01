```yaml
lens: fix-affected-set
outcome: reported
```

Findings: none.

Scope: the fix-affected-set lens checked F1, F2 and F5.

- **F2 (sites building `gatefixer.Deps`):** the only other literals that reach `gatefixer.Await` are the two the fix changed, `FixPlanAwait` (`planfixer.go:217`) and `FixVerifyAwait` (`verifyfixer.go:265`). Both now carry `Starter: deps.Starter`. The three `NewStrandFixer` sites (`loomcli/wiring.go:887`, `loomcli/gatefixer.go:226`, `gatecli/cardfixer.go:186`) already passed a runner as `Starter` and are unchanged. `webstercli/wiring.go:423` sets `c.starter = runner`, so the starter reaching both webster awaits is the shuttle runner and satisfies the `UsageLimitHolder` assertion.
- **F1 (stand-ins and capability):** `holdingStarter` and `seedUsageLimitWait` have no remaining references anywhere in the repo. The only non-test users of `UsageLimitHolder` are `gatefixer/await.go` and `gatefixer/doc.go`, plus the new compile-time assertion in `spawn.go:32`.
- **F5:** it is a single-site coverage gap in `newestTurnEnd`, so it has no set to rerun.

Not checked: F12 and F13 (docs), F3, F4, F6 to F11 (single-site behaviour), and whether `internal/gatefixer/doc.go:24` still matches the new hold semantics (it is outside the change set).

Tool calls made:
1. A Bash grep over the repo for `gatefixer.Deps{` literals, `Await` callers, leftover stand-in names and `UsageLimitHolder` users, to rerun F1's and F2's searches. My context held only the review's two named sites.
2. A Bash `sed` and grep of the three `NewStrandFixer` sites and the webster `Starter` fields, to check each passes a runner as `Starter`. These sites were not in my context.
3. A Bash grep of `webstercli` and `loomcli` starter wiring, to confirm `c.starter` is assigned the runner.
