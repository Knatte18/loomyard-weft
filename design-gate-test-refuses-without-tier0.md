# lym gate test refuses every call when the hub declares no gate.tiers.tier0

`gate-test-refuses-without-tier0` · Task · bug, gate, burler

Depends on: [`gate-target-list-read-cost`](design-gate-target-list-read-cost.md)

Imported from [issue #395](https://github.com/Knatte18/loomyard/issues/395) and [issue #398](https://github.com/Knatte18/loomyard/issues/398).

## Seen

Two agents in one task (a write step and code-review round 1 fixes) could not run any test through `lym gate test`.
Each call, including `lym gate test --gate darn-write ./internal/engine -- -run TestPython`, answered that the hub declares no tier (`gate.tiers.tier0`) and ran no test.
Raw `go test` is refused in these sessions, so the only remaining check was `go vet`.
The change landed with its tests compiled but never run, and no changed test was red-checked.
Provenance: task py-extract; notes Darn-Write.md, burler-code-r1.md.

A burler code-round-1 fix agent hit the same refusal on every tier.
It could neither run a trial of candidate heads against tree-sitter-python nor red-check anything,
and its instructions give no route for an experiment when the gate is unavailable.
Provenance: task py-enclose-name, note burler-code-r1.md.

## Idea

Validate at run start that the hub declares the tiers the gate needs, and fail early with a clear message naming the config key,
instead of failing at each agent's first test call.
Where a run still meets the refusal, it names the config key to add and the way forward for an agent that cannot edit hub config.
