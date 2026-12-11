# Run a worktree's code under the hub's `_tenter/` policy

lym's own programs start code an LLM wrote in a task worktree, outside any tent.
While `shuttle.tenting` is on, that code now runs inside tenter, under the same `_tenter/` policy in the Bolt checkout that every agent session reads.
This closes paths 1, 3, 4, 5 and 6 of `docs/research/llm-code-run-unconfined.md`:

- gate tier commands and build steps (`lym gate test`, `lym gate red-first`);
- a plan card's Verify line that is not a single gate call, in `card-verify` and in webster's `record-batch` re-run;
- Drift's capture and compare;
- the hardener's dev deploy (`go run ./tools/deploy -dev`);
- the `language.rename_checks` commands.

## What changes for a hub with tenting on

- `_tenter-gate/` is no longer read. Gates use `_tenter/`, so the llm tier gets the network that policy grants.
- A missing `tenter` (off Linux included) or a refused start now fails the step with a way forward.
  A gate used to warn and run unconfined.
  Session launches are unchanged: with no `tenter` they still start unconfined with a warning.
- The policy must allow what these steps need to read, write and reach.
  `red-first` runs that check out the base also need a grant for the checkout under lym's temp root.
- tenter passes on only the variables the policy keeps.
  lym sets its own variables for a command again inside tenter (hub env, tier, step and build env, `GOFLAGS`, slot variables).
  Anything else the code inherited must be kept by the policy.
  The dev deploy gets no variables set again.

## Design decisions

- `shuttleengine.CodeRunConfinement` is the one resolver. It reads the switch, then makes a check start of tenter.
  Engines get it as an injected `Confine` func; a nil func runs unconfined, as standalone webster does.
- The variables set inside tenter are written into the wrapped line by name (`NAME="$NAME"`), so a logged line shows no value.
- A Drift main capture resolves tenter before it moves the baseline, so a refusal leaves the baseline in place.
- A rename check that tenter cannot start returns `ErrRenameCheckUnconfined`, so the refusal blames tenter and not the rename tool.
- A gate call written as a Verify line is not wrapped, since the gate confines its own tier commands. A farm run is never wrapped.
- Without tenter's namespaces layer, a timeout or cancel leaves the wrapped program's process group running.
  This is documented rather than refused, so that such a machine can still run gates.
  The group kill belongs in tenter.
- The gate's leftover-process sweep does not see processes inside tenter.

## To check by hand

The tests use stand-in `tenter` scripts. On a Linux hub with tenting on and a real, approved `_tenter/` policy:

- run `lym gate test` over each tier, the llm tier included;
- run `lym gate red-first`, a Drift capture and compare, `lym harden sandbox new` with a stale `.dev-bin`,
  and a batch with a symbol rename.

## Merge danger

**Door:** two-way
**Blast radius:** loom
