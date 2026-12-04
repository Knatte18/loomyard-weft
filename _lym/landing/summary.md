# gatecli: give a whole tmux-tier run a route past the refusal

`lym gate test` refuses a run agent's `--tier` or `--upto` call that reaches the tmux tier and names no package.
That refusal offered only one filtered test as a way forward, so a requirement for a whole tmux-tier run left an agent with no route.
The change gives such a requirement a route, and stops the instructions from asking for what the refusal forbids.

Closes #392

## What changes

- The refusal in `internal/gatecli/run.go` now says the call is refused on this machine and the farm alike.
  It also tells the agent to ask its parent when a whole run of the tier is needed.
  The single-test way forward stays.
- `--host farm` does not open the call.
  A farm tier run falls back to this machine when the farm cannot take it, so the memory and stray-process reasons for the refusal hold there too.
  The `internal/gatecli` package doc and `TestTmuxTierRefusal` cover the farm case.
- The help text of `lym loom decision add` in `internal/loomcli/decision.go` and `contracts/orchrole/orch-role.md` tell their reader to record no call, and rule no finding in scope, that asks a run's agents for a whole tmux-tier `--tier` or `--upto` run under the `go` scoper.
  They name the operator as the one to ask for that run, or a narrower proof: one package's run or one test's run.
  Under `autonomy: full` they always name the narrower proof.
- `contracts/stencils/loom/loom-template-arbiter.md` carries the same rule for the arbiter.
  It hands the call on when the board entry or the decision record itself asks for the whole run, and otherwise names the narrower proof.
- `contracts/stencils/loom/loom-rubric-code-review.md` no longer lets a review finding ask for a whole tmux-tier run.
  A finding names the package or the one test to run.
  When the review's reference text itself asks for the whole run, the review raises one MEDIUM finding of class `decision`.
  Its fix text defers the finding to the run's parent, who asks the operator or files a board note and accepts the work as it stands.

## Design decisions

- The issue offered three options; this change takes the second and third.
  The first, letting a run agent run the whole tier on the farm, is rejected because the farm does not lift the refusal's reasons.
- No agent of a run gets a way to run the whole tier.
  The route runs through the parent and the operator.

## Check by hand

Nothing was run by hand.
Open points to weigh:

- Under `autonomy: full` no question goes to the operator, so a whole-tier requirement has only the narrower-proof route in `contracts/orchrole/orch-role.md` and `internal/loomcli/decision.go`; check this is the intended end state.
- The `loom-rubric-code-review.md` bullet may still drop a whole-tier ask that only the review's reference text makes; check the bullet.
- The refusal is enforced in `internal/gatecli/run.go` for `--tier` and `--upto` calls only; check that the new instruction texts and the refusal wording claim no wider refusal than that.

## Merge danger

**Door:** two-way
**Blast radius:** loom
