# Fix step runs gate with no tier0 declared; every tier refused and no fallback route

`fix-step-gate-no-tier0-fallback` · Note · bug, gate, burler

Imported from [issue #398](https://github.com/Knatte18/loomyard/issues/398).

A burler code-round-1 fix agent ran `lym gate test` and the gate refused every tier, because the hub declares no tier0.

This is abnormal: the fix instructions tell the agent to run the gate, yet the run was started on a hub whose config makes every gate call fail. The agent was blocked from running a trial of candidate heads against tree-sitter-python and from every red-check. The instructions give no route for finding an answer by experiment when the gate is unavailable.

What to do: validate at run start that the hub declares the tier the gate needs, and fail early with a clear message; or give fix agents a documented fallback when the gate is unavailable.

Provenance: task py-enclose-name, note burler-code-r1.md.