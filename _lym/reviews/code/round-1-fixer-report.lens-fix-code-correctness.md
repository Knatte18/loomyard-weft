Task: check the fix commits 716afc924 and cfb312d1c, which change comments only, for correctness.

Neither commit changes code or tests. I checked the new text against the call sites already in context.

- `doc.go:520` now reads "prints one line for each tier run a rule keeps on this machine, naming the rule". The print site, `run.go:613-615`, prints only when `farmBar` returns a non-empty reason and `asksForFarm()` is true. That matches the sentence. A run that `placeTier` places locally with an empty cause prints nothing, and the sentence no longer promises a line for it. Line 521 is unchanged and still agrees.
- `cli.go:224` now says an empty `--host` reads `beam.gate_host` in the hub's own worktree with the farm on, and places as auto elsewhere. `run.go:198-199` supports this. `gateHost` is called only when `inHub && plainRoot == "" && cfg.Farm.Enabled && cfg.Farm.Listen != ""`. Otherwise `placeOn` stays empty. Both added lines are under 120 characters, and the `go vet ./internal/gatecli` run in the transcript passed.

One small gap, which I don't rate as a finding. "With the farm on" in `cli.go` omits the `cfg.Farm.Listen != ""` condition at `run.go:198`. It is the wording the review proposed, and it does not mislead in a way a reader would act on.

No findings.

Tool calls made: none. My context already held every file and span I needed.
