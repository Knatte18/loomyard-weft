# Name who runs a whole tmux tier, and keep it out of agents' asks

`lym gate test` refuses a run agent's call of the tmux tier that names no package.
The refusal held for `--host farm` too and named only the one-test form as its way forward.
So when a recorded decision or a Code-Review finding asked a run's agents for a whole run of the tier as proof, the fixer could not meet it and had nowhere to hand it.

## What changes

- The refusal in `internal/gatecli/run.go` now says the run is refused to every agent session, on this machine or the farm.
  Its way forward keeps the one-test form.
  It adds that a whole run of the tier is the operator's, run from a shell outside every agent session, and that the agent asks its parent for it.
  `TestTmuxTierRefusal` pins the new text and gains a row for an `--all` call with `--host farm`.
  The `gatecli` package doc follows.
- `contracts/orchrole/orch-role.md` tells the parent never to record a call, or rule a finding in scope, that asks a run's agents for a whole tmux-tier run.
  It names the alternative: ask the operator for that run, or name the package's or one test's run that counts as the proof.
- The help of `lym loom decision add` says the same, so the limit shows where a decision is recorded.
- The Code-Review rubric (`contracts/stencils/loom/loom-rubric-code-review.md`) gains a "Do not flag" bullet.
  It rules out a fix that needs a whole tmux-tier run, and a finding that wants tmux-tier proof names a package or one test instead.

## Design decisions

- The refusal stays in place on the farm.
  `--host farm` does not keep a tier run off this machine:
  `placeRun` in `internal/gatecli/farmroute.go` runs the tier locally when the farm bars it or the farm attempt falls back.
  So the memory and stray-process reasons for the refusal still hold for a farm call.
  Opening it would need a farm-only mode with no local fallback, which is a larger change than this one.
- The way forward names the operator, not the parent, as the one who runs the tier.
  An orch session also carries a strand name, so the refusal covers it too, and only the operator's own shell can make the run.
- The instructions name the tier as the tmux tier on a hub under the `go` scoper.
  Under any other scoper that tier is an ordinary tier, and the refusal does not apply.

## Merge danger

**Door:** two-way
**Blast radius:** gatecli
