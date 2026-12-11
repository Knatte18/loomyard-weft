## Goal

```markdown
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
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-ee6ce5 -->
- Ruled by arbiter on 2026-12-11, on finding F7, at round 1 at Code-Bouncer of run tent-gate-family: Option (a): state in the CodeRunConfinement doc and in internal/shuttleengine/doc.go that without tenter's namespaces layer a timeout or cancel leaves the wrapped program's process group running. Do not refuse, since code runs follow the session launch, which goes on with a warning when layers are missing.
<!-- /lym:ruling arbiter-r1-ee6ce5 -->

<!-- lym:ruling parent-802753 -->
- Ruled by parent on 2026-12-11, on finding F7: Option (a): document in the CodeRunConfinement doc and internal/shuttleengine/doc.go that without tenter's namespaces layer a timeout or cancel leaves the wrapped program's process group running. Refusing would stop every gate on such a machine for a LOW leak, not a confinement gap; the group kill belongs in tenter, raised with the tenter hub.
<!-- /lym:ruling parent-802753 -->
