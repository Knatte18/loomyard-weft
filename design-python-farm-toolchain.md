# The python farm toolchain, and a local run for any worktree toolchain the farm does not hold

`python-farm-toolchain` · Task · feature, farm, gate, docs · draft

Decision record: [Sketch](decision-python-farm-toolchain.md)

Depends on: [`python-red-first`](design-python-red-first.md)

Filed from the Sketch `python-support`; rewritten against the language table (`language-as-config` D9, 2026-12-05).

Takes: D6 whole, on the farm block and the farm kind registries of `internal/langtable`.

- The python row of `internal/langtable/languages.yaml` gains a `farm` block of its own, written as data:
  the programs `python3` and `uv`, a `version_pattern` accepting `<CPython>+uv<uv>`, its `program_path`,
  and the dependency kind `none`.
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

Delivers: python is a farm language, which `gate.farm.toolchains` may name;
any language's worktree toolchain that the farm neither holds nor is provisioned
runs on this machine with a named way forward;
a rebuilt anchor toolchain drains the listener.

Exports: the python row's farm block, the `uv-python` toolchain kind and its registry entries,
the provisioned-toolchain fields of `farmlisten.State`.

The part changes these packages:

- internal/langtable (about 40 changed lines)
- internal/farmwire (about 30 changed lines)
- internal/farmlisten (about 450 changed lines)
- internal/farmserve (about 150 changed lines)
- internal/gatecli (about 400 changed lines)
- docs (about 5 changed lines)
