# Python on the farm: uv-python toolchain, uv.lock wheels, python hub docs

Python becomes a farm language.
A python hub's tiers can run on the farm with the uv-managed CPython and the wheels its `uv.lock` names,
offline, and `docs/python-hub.md` lets an operator set such a hub up.

## What changes

### Toolchain

- The `python` row of `internal/langtable/languages.yaml` gains a `farm` block written as data:
  the programs `python3` and `uv`, a `version_pattern` accepting `<CPython>+uv<uv>`, `program_path: bin/python3`,
  the dependency kind `uv-lock`, and `run_settings` that run uv offline.
  The settings are `UV_OFFLINE=1`, `UV_PYTHON_DOWNLOADS=never`, `UV_PYTHON={toolchain}`,
  `UV_CACHE_DIR={temp}/uv-cache` and `UV_FIND_LINKS={root}/pythonwheels/wheels`.
  `system_packages` is empty, since a uv-managed CPython loads no library a base install lacks.
- The toolchain kind `uv-python` is new, named in `toolchainKindNames` and registered in `hubToolchains`
  (`internal/farmlisten/language.go`) and `serverToolchains` (`internal/farmserve/language.go`).
  The hub side resolves `uv python find` through `uv python dir` to the uv-managed install.
  The `hubToolchain` interface gains `carriedFiles`, the files a kind carries from outside its distribution's root,
  so the caller's `uv` travels into the distribution's `bin`.
- For every language, `farmlisten.State` records the toolchains the listener provisions and those the farm reports in
  its `farmwire.Hello`, rewritten on each hello.
  A farm attempt whose worktree toolchain is neither runs on this machine before anything is sent.
  The reason names both versions and the way forward, or the missing `.venv` when the anchor provisions none.
- `listenerDrainCause` (`internal/gatecli/farm.go`) drains the listener when the anchor worktree's toolchain,
  read through `farmlisten.CallerToolchain`, resolves to another version than the one the listener provisions.
  The listener rereads the anchor toolchain at most once a minute (`anchorToolchainRecheck`), since each read starts the programs.

### Wheel dependencies

- The dependency kind `uv-lock` is new, registered in each farm registry:
  its held-file layout in `dependencyLayouts` (`internal/farmwire/dependency.go`),
  its reader, wheel fetch and wheel filter in `hubDependencyKinds` (`internal/farmlisten/uvlock.go`, `pymarker.go`),
  and its cache walker in `serverDependencyKinds` (`internal/farmserve/python.go`).
- `github.com/BurntSushi/toml` joins `go.mod` for the reader, which accepts uv.lock version 1.
  `pymarker.go` evaluates markers for Linux, the hub's architecture and the toolchain's CPython.
  Only registry dependencies reachable over true edges are sent.
- Wheels are fetched from the lock's URLs and checked against sha256, then kept under the hub's `.lym/farm/wheels`.
  A three-tag wheel filter picks the wheels that fit the farm's CPython.
- The farm keeps one flat wheel directory, with one marker file per held name and version written after its wheels.
  The trim removes a held-wheels item's marker first and its wheels only after, so no run sees a package held without them.
- `farmBar` (`internal/gatecli/farmroute.go`) keeps a python tier local, naming the reason,
  for a git source, a dependency with no wheel that fits, a lock version other than 1, or no readable `uv.lock`.

### Docs

- `docs/python-hub.md` is new: the `.venv` build with `uv venv --relocatable` and the lock's export without the project,
  pytest tiers with `counter: pytest`, `results: junit` and `shared_build: true`, and the farm setup for a python hub
  (farm user `lymfarm`, the uv-managed CPython, the anchor worktree's `.venv`, `uv.lock`, the glibc bound,
  the JUnit file's 32 MiB bound, and what keeps a run local).
- `docs/gate-farm.md`, `docs/languages.md` and `docs/overview.md` name the python row, the `uv-python` and `uv-lock` kinds,
  and point to `docs/python-hub.md`.
- The `farm.toolchains` comment in `internal/gateslot/template.yaml` names python.
  A python entry there sends its CPython alone, with no wheels.

## Design decisions

- The python farm block is data in the language table; the kind's server registry entry derives at run time
  only a setting no placeholder can state.
- A toolchain the farm neither holds nor is provisioned with falls back to this machine before sending, for every language,
  so a mismatch no longer fails on the farm.
- A listener state record that cannot be read leaves the farm to judge the toolchain, as before.

## To check by hand

- The farm round trip is not tested: no test runs a python hub's `shared_build` tier on a test farm.
  The change ships unit tests over cuts of real `uv.lock` files (`internal/farmlisten/testdata/uvlock`).
  Run a python hub's tier on a farm with a uv-managed CPython and confirm it passes offline from the sent wheels.
- Confirm that the build command in `docs/python-hub.md` makes a working `.venv` on a real python hub.
- Confirm that a listener drains when the anchor worktree's `uv` or CPython is replaced.

## Merge danger

**Door:** two-way
**Blast radius:** farm
