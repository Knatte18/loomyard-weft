## Goal

```markdown
Filed from the Sketch `python-support`; rewritten against the language table (`language-as-config` D9, 2026-12-05).
Merged on 2026-12-06 (operator) from `python-farm-toolchain`, `python-farm-deps` and `python-hub-docs`:
one run for the farm side of Python and the python hub's docs.

Takes: D6, D7 and D8 whole, and D5's documented setup.

## Toolchain

- The python row of `internal/langtable/languages.yaml` gains a `farm` block of its own, written as data:
  the programs `python3` and `uv`, a `version_pattern` accepting `<CPython>+uv<uv>`, its `program_path`,
  and the dependency kind `uv-lock`.
  Its `run_settings` hold `UV_OFFLINE=1`, `UV_PYTHON` through the `{toolchain}` placeholder
  and `UV_CACHE_DIR` inside the run's `{temp}`.
  The kind's server registry entry derives at run time only a setting no placeholder can state.
  Any OS package the CPython loads goes in the block's `system_packages`,
  which the farm user's setup script installs, since the farm installs none itself.
- A toolchain kind `uv-python` (new), named in `toolchainKindNames` in `internal/langtable/langtable.go`,
  registered in `hubToolchains` (`internal/farmlisten/language.go`)
  and `serverToolchains` (`internal/farmserve/language.go`), with its line in `docs/languages.md`'s kinds table.
  The hub side resolves `uv python find` through `uv python dir` to the uv-managed install;
  the `hubToolchain` interface gains the extra files a kind carries from outside its distribution's root,
  so the caller's `uv` travels into the distribution's `bin`.
- For every language: `farmlisten.State` (`internal/farmlisten/state.go`) gains the toolchains the listener provisions
  and those the farm's `farmwire.Hello` reports holding, rewritten on each hello.
  A farm attempt whose worktree toolchain is none of them runs on this machine before it sends,
  naming both versions and the way forward, or the missing `.venv` when the anchor provisions none.
- `listenerDrainCause` (`internal/gatecli/farm.go`) drains the listener when the anchor worktree's toolchain,
  read through `farmlisten.CallerToolchain`, resolves to another version than the one it provisions.

## Wheel dependencies

- A dependency kind `uv-lock` (new) joins `dependencyKindNames` in `internal/langtable/langtable.go`,
  with its line in `docs/languages.md`'s kinds table.
  It is registered in each farm registry:
  its held-file layout in `dependencyLayouts` (`internal/farmwire/dependency.go`),
  its uv.lock reader, wheel fetch and wheel filter in `hubDependencyKinds` (`internal/farmlisten/language.go`),
  and its cache walker in `serverDependencyKinds` (`internal/farmserve/language.go`).
- A TOML library in go.mod, the uv.lock reader of version 1,
  and marker evaluation for Linux, the hub's architecture and the toolchain's CPython.
- Registry dependencies reachable over true edges.
- The farm's flat wheel directory, with one marker file per held name and version written after its wheels,
  and `UV_FIND_LINKS` at that directory in the python row's `run_settings` through the `{root}` placeholder.
- Wheel fetch from the lock's URLs checked against sha256, and the three-tag wheel filter.
- `farmBar` (`internal/gatecli/farmroute.go`) keeps python tiers local, naming the reason,
  for a git source, an unsendable dependency, a lock version other than 1 or no readable uv.lock.
- The tier1 farm test runs the gate.build command `docs/python-hub.md` holds,
  and its counts come from the JUnit file the farm returns.

## docs/python-hub.md

`docs/python-hub.md` (new) lets an operator set up a python hub, its gate, red-first and farm:

- One `.venv` per worktree made by gate.build with `uv venv --relocatable` and the lock's export without the project,
  and pytest's `pythonpath`; the gate.build section holds the build command D7 names.
- Tiers running `.venv/bin/python -m pytest` with `counter: pytest`, `results: junit` and `shared_build: true`,
  pytest as the one runner.
- The farm on a python hub, set up as `docs/gate-farm.md` describes, with the farm user `lymfarm`:
  the uv-managed CPython, the anchor worktree's `.venv`, `uv.lock`, the glibc bound, the JUnit file's 32 MiB bound,
  and what keeps a run local.
- `docs/gate-farm.md`'s python language, toolchain, wheel dependencies and what keeps a run local.
- The language table's python row named wherever the docs describe python's settings,
  and a line in `docs/languages.md` pointing to `docs/python-hub.md`.

## Delivers

- python is a farm language, which `gate.farm.toolchains` may name;
  any language's worktree toolchain that the farm neither holds nor is provisioned
  runs on this machine with a named way forward;
  a rebuilt anchor toolchain drains the listener.
- A python hub's tiers run on the farm with its toolchain and wheels sent, offline,
  and stay on this machine with a named reason when the lock cannot be sent.
- An operator can set up a python hub from `docs/python-hub.md`.

Exports: the python row's farm block, the `uv-python` toolchain kind and its registry entries,
the provisioned-toolchain fields of `farmlisten.State`;
the `uv-lock` dependency kind, with its uv.lock reader and wheel filter in farmlisten,
its held-file layout in farmwire and its cache walker in farmserve;
`docs/python-hub.md`.

The task changes these packages:

- go.mod (about 5 changed lines)
- internal/langtable (about 55 changed lines)
- internal/farmwire (about 90 changed lines)
- internal/farmlisten (about 1350 changed lines)
- internal/farmserve (about 300 changed lines)
- internal/gatecli (about 800 changed lines)
- docs (about 360 changed lines)
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-06): Python farm round-trip test deferred to a note

Decision: Drop the tier1 farm test that runs a python hub's shared_build tier on a test farm from this run. The run ships the tier0 tests over a cut of a real uv.lock. The farm round-trip test is filed as a board note for a session where Python is allowed.

Rationale: This machine has no uv-managed CPython, the test needs a local wheel index, and shuttle.deny_python refuses every Python run here, so the test would skip everywhere and could never be checked.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
