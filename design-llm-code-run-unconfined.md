# Study every path where lym runs code an LLM wrote outside a tent

`llm-code-run-unconfined` · Task · research, gate, shuttle · starting · Worktree-Create

## The question (operator, 2026-12-10)

lym itself counts as safe.
A tented LLM is not enough when code that an LLM wrote later runs outside a tent:
an agent can write a test, a build step, a hook or a script that a part of lym outside the tent runs.
A tented agent that runs such code from its own shell keeps it in its tent, since tenter confines the whole process tree.
The gap is every place where lym's own unconfined programs run code an LLM wrote.

## The study

Map every path by which lym, outside any tent, starts a process that runs code or config an LLM may have written in a worktree or in Bolt.
Candidates to check, not a closed list:

- Gate tiers and build steps lym runs itself, outside an agent's shell: shed and batten rows, go-driven rows, Finalize, landing and upkeep gates.
- The farm: code shipped to and run on a farm machine.
- Git hooks and git config in task worktrees and in Bolt, run by lym's unconfined git calls.
- Generators, formatters, `go generate`, `go:build` tool runs, Makefiles, npm, uv and dotnet scripts the gate or lym calls.
- Config lym reads that names a program to run, such as hub, gate and language config an agent can edit.
- The dobby, creel's daemon, the board pusher and any other unconfined lym program that executes a worktree file.

For each path, the report states: where it starts, what LLM-written input it runs, whether a tented agent can change that input,
and what would close it: running it under tenter with the hub's one `_tenter/`, or not running that input at all.

## Output

A report committed under `docs/research/`, ending with a proposed list of changes, one per path, for the operator to turn into tasks.
It changes no code.
