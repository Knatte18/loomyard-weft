# Tier1 farm test for a python hub: uv-managed CPython, a local wheel index and JUnit counts

`python-farm-roundtrip-test` · Note · feature, farm, gate

Depends on: [`python-farm`](design-python-farm.md)

## Seen (python-farm, 2026-12-06)

`python-farm` built the python farm language without its tier1 round-trip test.
That test runs a python hub`s shared_build tier on a test farm with a uv-managed CPython, the gate.build `docs/python-hub.md` documents and a lock of one small wheel, its counts from the returned JUnit file.
It needs a uv-managed CPython, pytest and its wheels served from a local index the test runs, and a Python run to check it; this machine has no uv-managed CPython and lym sessions refuse Python (`shuttle.deny_python`).

## Idea

Build and check the test in a session where Python is allowed, on a machine with a uv-managed CPython.