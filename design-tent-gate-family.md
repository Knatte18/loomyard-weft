# Run gate tiers, raw Verify lines, Drift, the hardener deploy and rename checks under the hub _tenter

`tent-gate-family` · Task · bug, gate, drift, webster, profiles

Depends on: [`tenter-config-dir-in-bolt`](design-tenter-config-dir-in-bolt.md), [`go-toolchain-local`](design-go-toolchain-local.md)

## Why

The study `docs/research/llm-code-run-unconfined.md` (paths 1, 3, 4, 5 and 6) maps where a run's driver,
outside every tent, runs code an LLM wrote in the task worktree.
The operator decided on 2026-12-10 that all of it runs under tenter: confining the LLM alone is not enough
when lym's driver runs the code that LLM wrote.

## What to build

Run each of these under tenter with the hub's one `_tenter/` in Bolt, the same `TENTER_CONFIG_DIR` the LLM sessions use:

- every local gate tier command and the build step (`gaterun.NewShellChild`), replacing the `_tenter-gate/` wrap from c8d19684a;
  `_tenter-gate/` goes away, and the llm tier gets the network the `_tenter/` policy grants;
- each raw plan card Verify line that is not a single gate call (`cardverify/runner.go`, `verifyrun/run.go`);
- Drift's capture and compare steps (`driftengine/steprun.go`);
- the hardener's dev deploy, `go run ./tools/deploy -dev` (`hardencli/cli.go`);
- the language rename checks (`languageconfig/renamecheck.go`).

All follow `shuttle.tenting` as the LLM sessions do.
When tenting is on and tenter is missing or refuses, the step fails with the same way forward the session launch names,
never falls back to running unconfined.
Farm runs stay out: the farm isolates them itself.
