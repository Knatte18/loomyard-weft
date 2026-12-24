# Name the scribe Rust skills in the Rust preset

`lym config preset rust` now also sets `language.skills` to `scribe:rust-code` and `scribe:rust-testing`,
as the Python and TypeScript presets do for their languages.
The scribe plugin ships both skills, but the `rust` row of `internal/langtable/languages.yaml` named none,
so the code-writing and reviewing roles of a Rust hub loaded no skill for their language.

`docs/rust-hub.md` says which skills the preset sets, in place of the statement that scribe ships no Rust skills.
The Rust row of `TestApplyPreset` checks the two skills and that the preset writes the `language` module.

A preset is written only when asked, so a Rust hub set up earlier keeps its config.
To pick the skills up, set `language.skills` there or run the preset again,
which replaces the value of every key the preset names.
A machine whose scribe plugin predates the Rust skills needs the plugin updated first.

## Merge danger

**Door:** two-way
**Blast radius:** langtable
