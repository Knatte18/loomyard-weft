# The python farm toolchain, and a local run for any worktree toolchain the farm does not hold

`python-farm-toolchain` · Task · feature, farm, gate · draft

Decision record: [Sketch](decision-python-farm-toolchain.md)

Depends on: [`python-red-first`](design-python-red-first.md)

Filed from the Sketch `python-support`.

Takes: D6 but its sentence that a hub whose scoper is python runs that language, which python-farm-deps builds with D7: farmwire's python language with the program list python3 and uv read whole by farmPrograms and the tool-skip check; the python hub row resolving uv python find through uv python dir, the hub-side seam for extra files carrying uv into the distribution's bin, the version form <CPython>+uv<uv>; the farm-side python row with UV_OFFLINE, UV_FIND_LINKS at the python dependency root's wheel directory (filled by python-farm-deps), UV_PYTHON and UV_CACHE_DIR; for every language, the listener's state record of provisioned and farm-held toolchains rewritten on each hello, the local run before sending when the worktree toolchain is none of them with both versions and the way forward, the missing .venv line, and the listener drain on a changed anchor toolchain. Until python-farm-deps lands, python reaches the farm only through gate.farm.toolchains, which D6 sends with no dependencies.
Delivers: gate.farm.toolchains may name python; any language's worktree toolchain that the farm neither holds nor is provisioned runs on this machine with a named way forward; a rebuilt anchor toolchain drains the listener.
Exports: farmwire.LanguagePython, the python hub and farm rows, the provisioned-toolchain fields of farmlisten.State

The part changes these packages:

- internal/farmwire (about 80 changed lines)
- internal/farmlisten (about 450 changed lines)
- internal/farmserve (about 200 changed lines)
- internal/gatecli (about 450 changed lines)
