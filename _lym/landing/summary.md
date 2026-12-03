# gatecli: say why a tier run asked for the farm stays on this machine

A call that asks for the farm, with `--host farm` or with `beam.gate_host` naming the farm, used to run a tier locally without a word when a rule kept it off the farm.
`lym gate test --tier 0 --host farm` in a .NET hub, whose tiers set `shared_build`, ran on the caller's machine and printed nothing about it.
Now each such tier run prints one line to stderr before it runs:

```
gate test: <run label> runs on this machine, not the farm: <reason>
```

A call that did not ask for the farm prints nothing new.
The call is not refused: the run goes ahead locally, as before.

## What changes

- `farmRoute` in `internal/gatecli/farmroute.go` becomes `farmBar`, which returns the reason a run may not go to the farm, or `""` when it may.
  The conditions and their order of evaluation are the old ones, so the set of runs that go to the farm is unchanged.
  Each condition now names itself: `gate.farm.enabled` false, `gate.farm.listen` empty, a local host, an `-overlay` flag, a temp checkout,
  a call outside a hub, a call inside an enclosing run's slot, `--copies`, a vstest results file, several vstest invocations,
  `shared_build`, `memory_mb` and a tier whose `farm` key is false.
- `asksForFarm` decides whether to print: the call's `--host` names the farm, or the `beam.gate_host` it read while the farm was on does.
- `runGreenAware` in `run.go` prints the line when `farmBar` returns a reason and `asksForFarm` holds, then routes on `farmBar` returning `""`.
- `keynames.go` gains the tier key leaves the reasons cite: `results`, `shared_build` and `farm`.
- `doc.go` describes the line.
- The notes in `docs/research/` on the .NET farm trial now say the notice exists, and that a shared build on the farm and `dotnet` not starting there are still open.

## Design decisions

- The notice is printed, not turned into a refusal.
  A `beam.gate_host` of `farm` is a preference for a whole hub, and many tier runs under it legitimately stay local, so a refusal would break them.
- Running a shared build on the farm is not attempted here.
  The trial notes keep it open.
- The line is limited to calls that asked for the farm.
  A default call, where `beam.gate_host` is `auto`, keeps its quiet local runs.
- The reasons carry the key's full name, as `gate.tiers.tier0.shared_build`, so a reader can find the setting.

## Check by hand

- `doc.go` says the line is printed for a call whose `beam.gate_host` names the farm while the farm is on in a hub's worktree.
  Check that sentence against the condition `asksForFarm` and `runGreenAware` apply.
- The stays-local line is covered by one row of `TestRunFarmFallsBackAndRerunsLocally`, a tier whose `farm` key is false under a farm host,
  and by `TestFarmBar`, which pins every reason string but three.
  The reasons for a call outside a hub, a call inside an enclosing run's slot and `--copies` have no row.
  The line itself is asserted only in the Linux integration test, so run `farmroute_integration_linux_test.go` on Linux before the merge.
  No other row asserts that a call that did not ask for the farm stays silent.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
