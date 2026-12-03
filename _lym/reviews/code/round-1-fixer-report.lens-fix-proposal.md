Task: challenge the F1 and F2 fixes the fixer carried out as proposed.

No findings.

- **F1** (`internal/gatecli/doc.go:520`): The new sentence matches the print site. `run.go:614` prints only when `farmBar` returns a reason and `asksForFarm()` is true. `farmroute.go:166` makes `asksForFarm()` true when `request.host == farm`, so "a call whose `--host` names the farm prints one line for each tier run a rule keeps on this machine, naming the rule" holds. A plain-worktree run with no bar prints nothing, and the sentence no longer promises a line for it. Line 521 still correctly covers the `beam.gate_host` case, since `placeOn == farm` is the other half of `asksForFarm()`.
- **F2** (`internal/gatecli/cli.go:224`): The new comment matches `run.go:198-199`. `gateHost` runs only in the hub's own worktree (`inHub && plainRoot == ""`) with `cfg.Farm.Enabled` and `cfg.Farm.Listen` set, and `placeOn` stays empty elsewhere. It also agrees with the `asksForFarm` comment at `farmroute.go:163`. The comment still opens with "host is the --host value", so it makes no claim about a non-empty `--host` that the guard would falsify.

Throwaway repositories created: none.

Tool calls made:
1. Ran `grep` on `farmroute.go` and `run.go` for `asksForFarm`, to confirm its definition and the print guard. My context held only `run.go:608-616`, not `farmroute.go`.
