# Run Rust gates on the farm

`farm-rust-support` · Task · enhancement, farm, gate

Depends on: [`farm-two-machine-builds`](design-farm-two-machine-builds.md), [`gate-runs-view`](design-gate-runs-view.md), [`farm-tier1-cmd-lym-oom`](design-farm-tier1-cmd-lym-oom.md), [`scoping-whole-tree-tier2`](design-scoping-whole-tree-tier2.md), [`scoped-gates-miss-breaks`](design-scoped-gates-miss-breaks.md)

## Seen

lang-rust-row (0a0c9b06d) added Rust as a language row without farm support:
the `rust` row owns no farm block, so a Rust tier run stays on the caller's machine.
A `nextest` tier never goes to the farm on any hub, since no farm run reads the tool config file the gate writes.
No real `cargo`, `cargo-nextest` or `rustfmt` has run against that change.

## Build

The farm installs the Rust toolchain a paired hub needs and runs its Rust tiers, as it does for Go and .NET.

- Give the `rust` row of `internal/langtable/languages.yaml` a farm block.
- Add a rustup toolchain kind and a `cargo-lock` dependency kind, on the caller side and the farm side.
- Let a `nextest` tier go to the farm, with the farm run reading the gate's nextest tool config.
- Update `docs/rust-hub.md`.

## Limit

The machine this was triaged on has no `cargo` on PATH, so a test that needs real Rust tools skips there.
