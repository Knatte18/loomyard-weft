# lym gate test refuses every call when the hub declares no gate.tiers.tier0

`gate-test-refuses-without-tier0` · Task · bug, gate

Depends on: [`gate-target-list-read-cost`](design-gate-target-list-read-cost.md)

Imported from [issue #395](https://github.com/Knatte18/loomyard/issues/395).

Two agents in one task (a write step and code-review round 1 fixes) could not run any test through `lym gate test`.
Each call, including `lym gate test --gate darn-write ./internal/engine -- -run TestPython`, answered that the hub declares no tier (`gate.tiers.tier0`) and ran no test.
Raw `go test` is refused in these sessions, so the only remaining check was `go vet`.
The change landed with its tests compiled but never run, and no changed test was red-checked.
The fixture test's expected spans depended on a value only a test run shows, so the agent derived them by reading a grammar's external scanner.

This is abnormal: the only sanctioned test path refused outright, leaving agents with no way to run tests.
Either the hub's gate config should be validated or defaulted when the run starts, so a missing tier fails early instead of at each agent's first test call,
or the refusal should name the config key to add and the way forward for an agent that cannot edit hub config.

Provenance: task py-extract; notes Darn-Write.md, burler-code-r1.md.