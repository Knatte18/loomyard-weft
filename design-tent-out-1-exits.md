# Remove the git shim, the strand broker and the requests a tented session sends to the host

`tent-out-1-exits` · Task · enhancement, shuttle, git, cli, docs · running · Code-Burler-Review

Loomyard drops all tenting; a new tenter is designed in a repository of its own that knows nothing of Loomyard (operator, 2026-12-22).
This task removes the way out of a tent.

## Remove

- The git shim: `internal/gitshim` and `internal/gitshimcli`, with their commands.
- The strand broker, `internal/strandbroker`, and the requests a tented session sends through it to the host:
  the broker files of `internal/creelcli`, `internal/loomcli`, `internal/webstercli` and `internal/sandboxcli`, and the broker's use in `internal/gatecli/farm.go`.
- What `internal/tenting`, `internal/shuttleengine`, `internal/lymcwd`, `internal/lymdirs` and `cmd/lym` hold only for the shim or the broker.

## First

Check whether anything uses the broker without a tent or the shim, and keep that part.
Name in the change description what is kept and what uses it.

## Rules

- Delete; build nothing in its place. A command that took a tented branch and a plain one keeps the plain one, with unchanged behaviour outside a tent.
- Delete from `internal/tenting` only what this cut leaves unused. The rest goes later.
- In `internal/gatecli`, take only the broker's use in `farm.go`; the wrap around the gate tiers is another change's.
- Delete the tests, docs, PATTERN entries, contracts and stencil passages that describe the removed part. Add no test that something is gone.
- Research records under `docs/research` and `docs/benchmarks` stay as they are.
- Keep what protects without a tent, as `docs/research/llm-code-run-unconfined.md` lists it.
- The removed code stays readable at the tag `before-tenting-removal`.

## Done when

The tree builds, its gates pass, and no code or current doc names the shim or the removed part of the broker.