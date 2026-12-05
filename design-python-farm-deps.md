# A python hub's farm runs: uv.lock dependencies, wheel sends and the python farm language

`python-farm-deps` · Task · feature, farm, gate, docs · draft

Decision record: [Sketch](decision-python-farm-deps.md)

Depends on: [`python-farm-toolchain`](design-python-farm-toolchain.md)

Filed from the Sketch `python-support`; rewritten against the language table (`language-as-config` D9, 2026-12-05).

Takes: D7 whole, as a dependency kind `uv-lock` (new) declared in `internal/langtable`, registered on both farm sides and named in the python row's farm block in place of `none`:
a TOML library in go.mod, the uv.lock reader of version 1, marker evaluation for Linux, the hub's architecture and the toolchain's CPython,
registry dependencies reachable over true edges, the farm's flat wheel directory with one marker file per held name and version written after its wheels,
`UV_FIND_LINKS` at that directory in a python run's settings, wheel fetch from the lock's URLs checked against sha256, the three-tag wheel filter,
and the farm route keeping python tiers local naming a git source, an unsendable dependency, a lock version other than 1 or no readable uv.lock.
`docs/python-hub.md` (new) is created with its gate.build section holding the build command D7 names, which the tier1 farm test runs; python-hub-docs writes the rest.

Delivers: A python hub's tiers run on the farm with its toolchain and wheels sent, offline, and stay on this machine with a named reason when the lock cannot be sent.

Exports: the `uv-lock` dependency kind, with its uv.lock reader and wheel filter in farmlisten, its held-file layout in farmwire and its cache walker in farmserve; the gate.build command line in `docs/python-hub.md`.

The part changes these packages:

- go.mod (about 5 changed lines)
- internal/langtable (about 15 changed lines)
- internal/farmlisten (about 900 changed lines)
- internal/farmwire (about 60 changed lines)
- internal/farmserve (about 150 changed lines)
- internal/gatecli (about 400 changed lines)
- docs (about 35 changed lines)
