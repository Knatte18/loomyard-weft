# A python hub's farm runs: uv.lock dependencies, wheel sends and the python farm language

`python-farm-deps` · Task · feature, farm, gate, docs · draft

Decision record: [Sketch](decision-python-farm-deps.md)

Depends on: [`python-farm-toolchain`](design-python-farm-toolchain.md)

Filed from the Sketch `python-support`.

Takes: D7 whole: a TOML library in go.mod, the uv.lock reader of version 1, marker evaluation for Linux, the hub's architecture and the toolchain's CPython, registry dependencies reachable over true edges, the farm's flat wheel directory with one marker file per held name and version written after its wheels, wheel fetch from the lock's URLs checked against sha256, the three-tag wheel filter, and the farm route keeping python tiers local naming a git source, an unsendable dependency, a lock version other than 1 or no readable uv.lock. D6's remaining sentence: a hub whose scoper is python runs the python farm language, set in the python row's farm language (updating the D1 test's python row). docs/python-hub.md (new) is created with its gate.build section holding the build command D7 names, which the tier1 farm test runs; python-hub-docs writes the rest.
Delivers: A python hub's tiers run on the farm with its toolchain and wheels sent, offline, and stay on this machine with a named reason when the lock cannot be sent.
Exports: the uv.lock reader and wheel filter in farmlisten, python's dependency layout in farmwire, the gate.build command line in docs/python-hub.md

The part changes these packages:

- go.mod (about 5 changed lines)
- internal/farmlisten (about 900 changed lines)
- internal/farmwire (about 60 changed lines)
- internal/farmserve (about 150 changed lines)
- internal/gatecli (about 450 changed lines)
- docs (about 30 changed lines)
