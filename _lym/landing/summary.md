# Run Python tiers on the farm with a uv-managed CPython and lock wheels

A Python hub's tier runs can now go to the gate farm.
The language table's `python` row gains a farm block.
The farm gets a uv-managed CPython with the hub machine's `uv`, and a run gets the wheels its worktree's `uv.lock` needs, so the farm installs offline.
For every farm language, a worktree whose toolchain the farm cannot run stays on this machine before anything is sent.
The farm listener drains when the anchor worktree's toolchain changes.
`docs/python-hub.md` (new) documents a Python hub's setup.

## Toolchain

- `internal/langtable`: a `uv-python` toolchain kind and a `uv-lock` dependency kind.
  The python row's `farm` block names the programs `python3` and `uv`, `bin/python3` and a version pattern of `<CPython>+uv<uv>`.
  Its `run_settings` hold `UV_OFFLINE=1`, `UV_PYTHON_DOWNLOADS=never`, `UV_PYTHON={toolchain}`, `UV_CACHE_DIR={temp}/uv-cache` and `UV_FIND_LINKS={root}/pythonwheels/wheels`.
- `internal/farmlisten`: the hub-side `uv-python` kind resolves the interpreter `uv python find` prints in a worktree, through its links, to its install below `uv python dir`.
  An interpreter outside that directory, such as a system Python, fails the read.
  The version is `python --version`'s with `uv --version`'s appended, such as `3.12.7+uv0.13.9`, so a new CPython patch or uv provisions again.
  The `hubToolchain` interface gains `carriedFiles`, which sends the `uv` on PATH into the install's `bin`, and `anchorWayForward`.
- `farmlisten.State` gains `Provisioned`, the toolchains the listener provisions, and `Held`, the toolchains the farm's Hello reports, rewritten on each Hello.
  `State.ToolchainCause` names why a worktree toolchain that is neither stays local.
  It names both versions and the way forward, or what the anchor worktree lacks when the listener read no toolchain there.
- `internal/gatecli`: a farm attempt checks its worktree toolchain against that record before it sends, and falls back to this machine with that cause.
  The listener's own run-start check now also admits a toolchain the farm's Hello holds, so the two agree.
- `listenerDrainCause` drains the listener when the anchor worktree's toolchain resolves to another version than the one it provisions.
  The listener rereads it at most once a minute, since each read starts the toolchain's programs.
- `internal/farmserve`: the `uv-python` kind derives no setting at run time, since the row's placeholders state them all.

## Wheel dependencies

- `github.com/BurntSushi/toml` v1.6.0 joins `go.mod`; `internal/farmlisten/uvlock.go` reads a `uv.lock` of `version = 1`.
- An install starts from the lock's editable and virtual projects.
  It follows each dependency edge, every extra's and development group's included, whose marker holds for Linux, the hub's architecture and the toolchain's CPython.
  `internal/farmlisten/pymarker.go` evaluates PEP 508 markers and reads a variable it sets no value of, such as `extra`, as true.
- Each reached registry package version is one dependency, and a local package is followed and is none.
  Its wheels are those whose tags fit:
  `py3`, the toolchain's own `cpXY`, or an older `cpNM` with `abi3`; ABI `none`, `abi3` or `cpXY`; platform `any`, or a `manylinux` or `linux` tag of the machine.
- The listener fetches a missing package's fitting wheels from the lock's URLs into the hub's `.lym/farm/wheels`, checks each against the lock's SHA-256, and sends them with the package's marker last.
- `internal/farmwire` lays a wheel root out as a flat `wheels/` directory and one marker per package version, `held/<normalized name>/<version>`, which lists that version's wheels.
- On the farm, a marker with the wheels it lists is one trim item: a new item kind that removes the marker first, so no run reads a package as held while its wheels go.
- `farmBar` keeps a tier on this machine, naming the reason, for no readable `uv.lock`, a lock version other than 1, a reached package from git or a URL, or one with no fitting wheel.
  It asks the dependency kind's new `localCause`, which only `uv-lock` fills; Go and .NET keep their existing paths.
- The worktree's toolchain and that cause are each read once per gate call.

## Docs

`docs/python-hub.md` (new) covers the scoper and its bounds and the `.venv` the build step makes with `uv venv --relocatable` from the lock's export without the project.
It also covers pytest's `pythonpath`, `.venv/bin/python -m pytest` tiers with `counter: pytest`, `results: junit` and `shared_build: true`, red-first, the gate keys, `gate.refuse_raw`, `language.skills`, `language.rename_tools`, `shuttle.deny_python` and the farm.
`docs/gate-farm.md`, `docs/languages.md` and `docs/overview.md` name the python farm language, its kinds and what keeps a run local.

## Design decisions

- The farm round-trip test of a Python hub's shared-build tier on a test farm is left for a follow-up.
  It needs a uv-managed CPython and a local wheel index serving pytest, which no machine this change was made on holds, and it could never be checked here.
- The lock tests read a cut of the public `uv.lock` of aimasteracc/tree-sitter-analyzer, its source named in `internal/farmlisten/testdata/uvlock/README.md`.
  The cut keeps whole package entries and dependency lines and adds none.
  It covers an editable project, a Windows-only package, fork versions per CPython, a `cp36-abi3` wheel on CPython 3.12 and a machine with no fitting wheel.
  No recording covers a git source, a lock version other than 1 or a package reached only through a Windows-only one, so those cases have no test.
- A language the farm runs beside the hub's own, through `gate.farm.toolchains`, sends its toolchain and no wheels.
  Its dependencies are read with a toolchain of no version.
- The wheel-tag filter skips `musllinux` wheels, since the farm is a glibc distribution.

## Merge danger

**Door:** two-way
**Blast radius:** farm
