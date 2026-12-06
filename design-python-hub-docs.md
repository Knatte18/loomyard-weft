# docs/python-hub.md and the python lines of docs/gate-farm.md

`python-hub-docs` · Task · feature, docs · draft

Decision record: [Sketch](decision-python-hub-docs.md)

Depends on: [`python-farm-deps`](design-python-farm-deps.md)

Filed from the Sketch `python-support`; rewritten against the language table (`language-as-config` D9, 2026-12-05).

Takes: D8 whole, completing `docs/python-hub.md` around its gate.build section, and D5's documented setup.

- One `.venv` per worktree made by gate.build with `uv venv --relocatable` and the lock's export without the project,
  and pytest's `pythonpath`.
- Tiers running `.venv/bin/python -m pytest` with `counter: pytest`, `results: junit` and `shared_build: true`,
  pytest as the one runner.
- The farm on a python hub, set up as `docs/gate-farm.md` describes, with the farm user `lymfarm`:
  the uv-managed CPython, the anchor worktree's `.venv`, `uv.lock`, the glibc bound, the JUnit file's 32 MiB bound,
  and what keeps a run local.
- `docs/gate-farm.md`'s python language, toolchain, wheel dependencies and what keeps a run local.
- The language table's python row named wherever the docs describe python's settings,
  and a line in `docs/languages.md` pointing to `docs/python-hub.md`.

Delivers: An operator can set up a python hub, its gate, red-first and farm, from `docs/python-hub.md`.

Exports: `docs/python-hub.md`.

The part changes these packages:

- docs (about 320 changed lines)
