# The python farm toolchain, and a local run for any worktree toolchain the farm does not hold

`python-farm-toolchain` · Task · feature, farm, gate · draft

Decision record: [Sketch](decision-python-farm-toolchain.md)

Depends on: [`python-red-first`](design-python-red-first.md), [`farm-ssh-without-root`](design-farm-ssh-without-root.md), [`farm-dotnet-shm-skip`](design-farm-dotnet-shm-skip.md)

Filed from the Sketch `python-support`; rewritten against the language table (`language-as-config` D9, 2026-12-05).

Takes: D6 whole, on the farm block and kinds `language-table-farm` adds:
the python row's farm block written as data in `internal/langtable/languages.yaml`, with the program list `python3` and `uv`, the version form `<CPython>+uv<uv>`,
the run settings `UV_OFFLINE`, `UV_PYTHON` and `UV_CACHE_DIR`, and the dependency kind `none` until python-farm-deps;
a toolchain kind `uv-python` (new) declared in `internal/langtable` and registered on both farm sides,
the hub side resolving `uv python find` through `uv python dir` and carrying uv into the distribution's `bin` as an extra file, the server side deriving the settings the row cannot state.
For every language: the listener's state record of provisioned and farm-held toolchains rewritten on each hello,
the local run before sending when the worktree toolchain is none of them with both versions and the way forward, the missing `.venv` line, and the listener drain on a changed anchor toolchain.

Delivers: python is a farm language, which `gate.farm.toolchains` may name; any language's worktree toolchain that the farm neither holds nor is provisioned runs on this machine with a named way forward; a rebuilt anchor toolchain drains the listener.

Exports: the python row's farm block, the `uv-python` toolchain kind and its registry entries, the provisioned-toolchain fields of `farmlisten.State`.

The part changes these packages:

- internal/langtable (about 40 changed lines)
- internal/farmwire (about 30 changed lines)
- internal/farmlisten (about 450 changed lines)
- internal/farmserve (about 150 changed lines)
- internal/gatecli (about 400 changed lines)
- docs (about 5 changed lines)
