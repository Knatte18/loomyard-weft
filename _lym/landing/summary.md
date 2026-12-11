# Name the TypeScript skills in the typescript preset

A TypeScript hub's code-writing and reviewing roles loaded only the language-neutral skills:
the scribe plugin had no TypeScript set, so `language.skills` had nothing to name, and the hub's guide did not mention the key.
The scribe plugin now ships `scribe:typescript-comments`, `scribe:typescript-testing` and `scribe:typescript-build`.

## Changes

- `internal/langtable/languages.yaml`: the `typescript` row's preset gains a `language` module
  whose `skills` names those three, as the `python` row's preset names the Python set.
  `lym config preset typescript` so writes and commits three modules: `gate`, `lenses` and `language`.
- `docs/typescript-hub.md`: the preset paragraph lists `language.skills`,
  and a new `## Skills` section documents the key and its value.
- `docs/research/typescript-hub-trial.md` and its index entry in `docs/research/README.md`:
  the outcome records the `ts-language-skills-missing` finding as acted on.

## Tests

`TestApplyPreset` in `internal/configcli/preset_test.go` now expects three commits and the written list `gate, lenses, language`
for the typescript preset, and it loads the hub's `language` config after each successful preset
and checks `language.skills` against the row's list, for the typescript and python presets alike.

## Merge danger

**Door:** two-way
**Blast radius:** config
