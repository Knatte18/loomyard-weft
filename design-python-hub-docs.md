# docs/python-hub.md and the python lines of docs/gate-farm.md

`python-hub-docs` · Task · feature, docs · draft

Decision record: [Sketch](decision-python-hub-docs.md)

Depends on: [`python-farm-deps`](design-python-farm-deps.md)

Filed from the Sketch `python-support`; rewritten against the language table (`language-as-config` D9, 2026-12-05).

Takes: D8 whole, completing the `docs/python-hub.md` that python-farm-deps creates with its gate.build section, and D5's documented setup:
one `.venv` per worktree made by gate.build with `uv venv --relocatable` and the lock's export without the project, pytest's pythonpath,
tiers running `.venv/bin/python -m pytest` with `shared_build: true`, pytest as the one runner;
`docs/gate-farm.md`'s python language, toolchain, wheel dependencies and what keeps a run local;
the language table's python row named wherever the docs describe python's settings, and python's line in `docs/languages.md`.

Delivers: An operator can set up a python hub, its gate, red-first and farm, from `docs/python-hub.md`.

Exports: `docs/python-hub.md`.

The part changes these packages:

- docs (about 320 changed lines)
