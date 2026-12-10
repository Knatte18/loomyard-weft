# Take the gate tiers out of tenter: only LLMs run confined

`gate-out-of-tenter` · Note · enhancement, gate

Depends on: [`llm-code-run-unconfined`](design-llm-code-run-unconfined.md)

## What was seen

c8d19684a runs each local gate tier command and build step inside tenter while `shuttle.tenting` is on,
with `TENTER_CONFIG_DIR` set to `_tenter-gate/` in the hub's Bolt checkout and no network.
The llm tier starts real LLM sessions, which need the network, so it fails under that confinement.

## The decision (operator, 2026-12-10)

Only LLMs run under tenter, never code.
The gate runs deterministic code lym's own work writes, and it runs unconfined, with the network, as before c8d19684a.

## The work

- Remove the gate's tenter wrapping: `internal/gatecli/tenting.go`, its calls from the test and red-first verbs, and the wrapping in gaterun.
- Remove `_tenter-gate/` from lym's code and docs: gatecli's doc Confinement section, the shuttle template.yaml tenting comment
  and the docs/overview.md gate paragraph.
- Restore the gate docs on the `LYM_GATE_CHILD_` process tag, which a tenter-wrapped shell no longer passed on.
- An LLM session a gate tier starts follows `shuttle.tenting` as any other LLM session does.
