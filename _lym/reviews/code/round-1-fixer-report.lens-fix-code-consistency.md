```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the F1–F3 change set for agreement with its sibling code, tests and docs (fix-code-consistency lens).

Findings left unchecked: none. I re-ran the search for each finding's set:
- **F1:** both `tree.Dependencies` calls under `dependencyCtx` in `runFarmAttempt` now go through `boundFallback`.
- **F2:** `farmlisten` starts toolchain programs at two sites, `dependencies.go` and `provision.go`. Only the first got the fix (see the finding below).
- **F3:** `DependencySource{` is built at one site outside tests, `internal/gatecli/farmattempt.go:203`, and that site now sets the client.

Findings:

1. LOW. Changed text: `internal/farmlisten/dependencies.go`, `toolchainWaitDelay` and `cmd.WaitDelay` in `DependencySource.run`.
   Summary: `runToolchain` in `internal/farmlisten/provision.go:110-124` does the same thing (`exec.CommandContext` plus `cmd.Output()`) but still sets no `WaitDelay`.
   Evidence: `runToolchain` sets only `cmd.Dir, cmd.Env = dir, env`. The gathering can reach it under the dependency deadline. `worktreeTree.Dependencies` passes a `Toolchain` closure that calls `t.Toolchain(ctx)` with `dependencyCtx`, which leads to `CallerToolchain` and then `runToolchain` (for example `language.go:224-240`, the `uv python find/dir` calls). That path matters when the Python source checks which wheels fit.
   The new `run` doc comment says the step returns within a few seconds of the kill. The new summary line says a killed toolchain program no longer leaves the step waiting on a child that holds its pipes. Neither holds for programs started through `runToolchain`.
   Risk is low: those runs are short version and env probes that rarely start a child that holds the pipes.

No other disagreement found:
- `farmdoc.go:197-201` matches the new behaviour. Its earlier "goes without all of that language's, with a warning" now applies only to a failure before the deadline, and the following sentence covers the deadline.
- The `runFarmAttempt` doc at lines 492-495 agrees with the new branch.
- The `DependencySource.Client` field doc ("nil means http.DefaultClient") is still true.
- The edited summary lines match the code. The tests bullet correctly describes the two stall rows.
- The `stalledTree` and `endedLease` changes keep every existing row's behaviour: the first stall row still uses the own language, and the other leases name no missing dependency.

I created no throwaway repositories.

Tool calls:
- Grep for `DependencySource{` builders, `exec.CommandContext` sites in `farmlisten` and the dependency docs. My context lacked the sibling construction and exec sites.
- Read `farmdoc.go:195-212`, `provision.go:100-125` and `farmlisten/doc.go:103-115`. My context lacked the doc text the fix had to agree with and the twin exec site.
- Grep for the callers of `runToolchain`, to check whether the twin is reachable under the dependency deadline.
