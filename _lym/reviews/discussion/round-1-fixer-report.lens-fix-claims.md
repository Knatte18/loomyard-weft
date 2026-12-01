```yaml
lens: fix-claims
outcome: reported
```

fix-claims lens: I checked whether every sentence the fix added or rewrote holds against the code at HEAD.

no findings

These claims match the code:
- **D4, machine layer per hub:** `configengine.MachineFile` joins the module file to `ScratchDir(board)` (`internal/configengine/layers.go:123`).
- **D4, `Unset` refuses a missing key:** `RemoveKeys` returns "no key … in the file" for any missing key (`internal/yamlengine/layers.go:473-474`). `Unset` then writes nothing (`internal/configengine/set.go:140-143`).
- **D4, `account.json` records `config_dir`:** the record has a `ConfigDir` field tagged `json:"config_dir"` (`internal/shuttleengine/claudeengine/accountenv.go:54`).
- **D5, prune in `PickAccount`:** the prune is the `dropAbsentWorktrees` call (`accountkeeper.go:44`).
- **D5, older build refuses the new shape:** `ValidateMachine` refuses a changed shape (`internal/configengine/layers.go:367-369`).
- **D5, darwin pin:** `loggedIn` returns true on darwin (`accountpick.go:50`), pinned by `accountpick_test.go:180`.
- **D9, uncapped reset:** `usageLimitResetsAt` sets a dated clause to the next year with no cap (`usagelimit.go:63-66`).
- **D9, seven days:** `statusLineWindowLengths` caps `seven_day` at 7×24h, the longest window (`accountverbs.go:17-20`).
- **D9, fallback:** `usageLimitFallback` exists, at 30 minutes (`accountswitch.go:18`).
- **D9, load path:** `switchAtLoadLimit` leaves a turn end it does not switch to the load hold (`accountrelaunch.go:33-55`).
- **D1 and D10, strand name:** `agentname.StrandNameEnv` is `"LYM_STRAND_NAME"` (`internal/agentname/agentname.go:60`). It is read from the environment at `runsettings.go:178`, and the doc at `runsettings.go:24-25` says it "guards a mistaken write, not a determined one".
- **D5, the pair's teardown:** it exists as `battenshed.NewWorktreeTeardown` (`internal/battenshed/teardown.go:73`). Dropping the row there is a new behaviour the record states, not a claim about today's code.

Further tool calls (one):
- I read `usagelimit.go:55-75`, the accountswitch and accountverbs constants, `agentname`'s env constant and the battenshed teardown functions. My context held only the first half of `usageLimitResetsAt` and had not shown the fallback value, the window lengths, the env variable's value or the teardown site.
