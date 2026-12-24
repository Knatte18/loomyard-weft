# Name the scribe Rust skills in the Rust preset

`lym config preset rust` now sets `language.skills` to `scribe:rust-code` and `scribe:rust-testing`,
as the Python and TypeScript presets do for their languages.
Scribe ships both skills, but the `rust` row of `internal/langtable/languages.yaml` named none,
so a Rust hub's code roles loaded no skill for their language.

The preset now also writes the hub's `language.yaml`, replacing any `language.skills` it held.
A hub set up with the preset earlier gets the skills only when the preset is run again,
which also replaces the values of the other keys the preset names.

`docs/rust-hub.md` describes the setting in place of its statement that scribe ships no Rust skills,
and `TestApplyPreset` covers the Rust row's skills and the extra config commit.

## Merge danger

**Door:** two-way
**Blast radius:** preset
