# Timed gate calls go to the farm, not --host local

`timed-calls-on-farm` · Task · enhancement, gate, farm, pattern · running · Code-Burler-Review

The darn stencils tell a run's agent to pass `--host local` on every timed call
(`contracts/stencils/darn/darn-fragment-make-change.md` and `darn-fragment-make-change-gated.md`).
So every measurement call of a gate-speed run lands on the hub machine, whatever `beam.gate_host` says.
On 2026-12-18, 43 of the last 120 gate calls on Neve were such calls, with Neve at load 25 on 12 threads,
while Septim's slot wait averaged 2 seconds.
A timed call on a loaded hub also gives noisy times.

## Change

- The stencils ask for one `--host` value on every run whose times are compared, and name `--host farm` as that value
  when the hub has a farm peer whose scoper serves the package's language; `--host local` only when no farm serves it,
  or when the decision record names local times.
- Any other shipped instruction text that names `--host local` for agents gets the same rule.
- The orch's answer to a run's measurement request (the autonomy module's reply) names the host the same way.
- No gate call of a run passes `--host local` unless a rule above gives it.
