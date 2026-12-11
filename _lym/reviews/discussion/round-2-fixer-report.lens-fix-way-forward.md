```yaml
lens: fix-way-forward
outcome: reported
```

I checked the ways forward this fix introduced. Findings:

1. MEDIUM — D1, Finalize-landing bullet: "naming the way forward: the operator runs `lym loom step` from a host shell in the worktree."
   This way forward leaves out the run's driver. D1 itself says the landing runs inside `lym loom step` under either a tented driver agent or a Go driver `lym loom drive`. Neither the bullet nor any other part of D1 says that driver stops, parks or halts the run when the landing refuses. With the driver still live, it can step Finalize again inside the tent and hit the same refusal. The operator's host-shell `lym loom step` would then drive the same run at the same time as that driver.
   Evidence: `internal/loomcli/cli.go:411-423`. `step` is a role-audience verb that "drive[s] exactly one producer". Its help names `lym loom start` (which spawns the LLM driver) and a driverless seed as its routes, and gives no operator path that coexists with a live driver. The way forward should first name what happens to the driver (the run halts on the refusal and its driver lets go), then the host-shell step.

The other ways forward hold:
- **Marked intake close.** The operator can rerun it from a host shell. `closeCmd` is an operator-audience verb (`internal/boardcli/intake.go:148-163`). Its help says "It also closes an issue left open by a failed import close", and the listed-issue check applies only to the intake strand.
- **`failed` line with no retry.** This makes progress. `IntakeState.Failed` leaves those issues out of the dobby's listing "until a listing no longer shows them open" (`internal/dobbyengine/intake.go:56-58`), so a held close is not re-taken on every timer run.
- **D4 refusals and the new test rows.** These are reachable from the states they name.

Tool calls:
- `internal/boardcli/intake.go:140-224,470-540`: checked whether the operator can run the close from a host shell (caller checks, audience, behaviour on an import-left issue). My context had only the grep lines.
- `internal/loomcli/cli.go` `step` help and `internal/dobbyengine` grep for `Failed`: checked whether `lym loom step` can be run by the operator, and how `failed` intake lines are handled. My context lacked both.
- `internal/dobbyengine/intake.go:50-64`: checked what `IntakeState.Failed` does to the next listing. The grep showed only the field name.

I created no throwaway repositories.
