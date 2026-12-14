# Run Rust gates on the farm

`farm-rust-support` · Note · enhancement, farm, gate

## Seen

lang-rust-row (0a0c9b06d) added Rust as a language row, but left farm support for Rust out: a Rust tier run stays on the caller's machine.
Its commit also says no real `cargo`, `cargo-nextest` or `rustfmt` has run against the change.

## Idea

The farm installs the Rust toolchain a paired hub needs and runs its Rust tiers, as it does for Go and .NET.