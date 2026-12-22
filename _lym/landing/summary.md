# Remove the tent around the code lym runs in a worktree

`shuttle.tenting` now confines LLM sessions only.
The code lym's own programs start in a worktree runs outside tenter whatever the switch says,
with the command, environment, limits and output it had with tenting off.
Lym drops all tenting, and a new tenter is being designed in a repository of its own; this is the code-run part.
The removed code stays readable at the tag `before-tenting-removal`.

## What is gone

The wrap, its check start and its "fails instead of running unconfined" refusal, around:

- tier commands and build steps of `lym gate test` and `lym gate red-first`, including red-first's probe of the base checkout;
- a plan card's Verify line that is not one gate call;
- Drift's capture and compare;
- the hardener's `.dev-bin` deploy;
- the language rename checks;
- the format and unused-import programs.

With it go `shuttleengine.CodeRunConfinement`, `hubgeom.CodeRunConfiner` and the `Confine`/`Confinement` fields
that carried the confinement to each runner.
`internal/tenting` loses what only a code run used, the empty stand-ins for a start made inside a tent included.

## What stays

- The wrap around LLM sessions, and `shuttle.tenting` itself, `shim` included.
  The key's template comment and the docs now describe sessions alone.
- Protections that need no tent, such as `GOTOOLCHAIN=local`, `-mod=readonly` and taking the git shim off `PATH`.
- `langtable`'s tent settings, which tented sessions and `lym machine restore-bytes` still read.
- The strand broker's use in `internal/gatecli/farm.go`.

No config key is retired: the wrap had none of its own.

## Effect for a hub with tenting on

Code an LLM wrote now runs unconfined when a program outside every tent starts it.
`docs/research/llm-code-run-unconfined.md` records paths 1, 3, 4, 5 and 6 as closed by tenting;
this change reopens them, and the research record is left as written.

A step that a tented session starts from its own shell no longer gets a nested start of its own.
It runs in the session's tent, with that session's access to the account's config directory and variables.

## To check by hand

- Confirm that the stand-ins for a start made inside a tent had no user left
  (`internal/tenting/tenting.go`, `forAgent`): no remaining caller of `ForAgent` should start a session from inside one.
- No gate run or hardener deploy was tried by hand on a hub with `shuttle.tenting` on.
- `TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker` in `internal/creelcli` was not run.
  It needs tier 2 and a real tenter, and it drives the edited `AgentConfinement` call in `smoke_broker_sandbox_test.go`.

## Merge danger

**Door:** two-way
**Blast radius:** gate
