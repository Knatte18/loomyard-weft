# Name the scribe Rust skills in the Rust preset

`rust-preset-skills` · Task · enhancement, profiles, docs · draft

Depends on: [`scribe-skill-switch`](design-scribe-skill-switch.md), [`peer-join-and-roles`](design-peer-join-and-roles.md), [`peer-carried-farm-runs`](design-peer-carried-farm-runs.md), [`farm-starts-own-server`](design-farm-starts-own-server.md), [`peer-lan-and-relay`](design-peer-lan-and-relay.md), [`farm-hub-one-switch`](design-farm-hub-one-switch.md)

## What was seen

Scribe now ships `rust-code` and `rust-testing`.
The `rust` row of `internal/langtable/languages.yaml` sets no `language.skills`,
so the code roles of a Rust hub load no skill for their language.
The section "Skills, lenses and rename tools" of `docs/rust-hub.md` says that scribe ships no Rust skills, which no longer holds.

## Idea

- The `rust` preset sets `language.skills` to `scribe:rust-code` and `scribe:rust-testing`, as the Python and TypeScript presets do.
- `docs/rust-hub.md` says which skills the preset sets.
- Tests that pin the presets' skill lists cover the Rust row.
