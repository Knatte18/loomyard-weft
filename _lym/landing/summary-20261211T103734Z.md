# Write a language's starting hub config with `lym config preset`

A new TypeScript or Python hub starts with `gate.scoper: none` and no tiers.
Until now the operator copied the scoper, the build step, a whole `tier0` block, the inert paths, `refuse_raw`
and `lenses.lens_set` by hand from the language's setup guide.
A row of the language table may now hold a `preset`: the config a new hub of that language starts from.
`lym config preset <language>`, run from the hub's prime, writes that preset into the hub's default layer.

## What changes

- `internal/langtable`: a row may hold a `preset`, a mapping of config module names to dotted keys and their values.
  The parser keeps the file's order and renders each mapping or list as one flow YAML value,
  in the form `lym config <module> --set` takes.
  It refuses a preset that is not a mapping, a module with no key, a module or key named twice, and a null value.
- `languages.yaml`: the `python` and `typescript` rows carry the setup of `docs/python-hub.md` and `docs/typescript-hub.md`.
  Each sets `gate.scoper`, `gate.build`, `gate.tiers.tier0`, `gate.gates.webster.scope: diff`, `gate.inert_paths`,
  `gate.refuse_raw` and `lenses.lens_set`.
  The python preset also sets `language.skills`, `language.rename_tools`, `language.rename_checks`
  and `shuttle.deny_python: false`.
- `internal/configcli`: the new `lym config preset <language>` subcommand writes each preset module as one write to its hub file.
  It uses the same path as `--layer default --set`, so the module's loader checks each write,
  which is then committed in the Bolt checkout and recorded as hub events.
  It takes the default-layer write guard, refuses a worktree of no hub,
  and refuses a language with no preset, naming the languages that have one.
  It stops at the first module whose write fails or stays uncommitted, naming the modules already written;
  running it again writes every key anew.
  `setHubWide` is split so the verb reuses its write and commit (`writeHubWide`) without the per-module envelope.
- Docs: `docs/languages.md` describes the preset and adds it as a step in adding a language.
  The two hub guides gain a "The preset" section, and `docs/overview.md` lists the verb.
  The TypeScript trial report's preamble and index entry record the hub setup finding as acted on.

## Design decisions

- The preset lives in the language table, as data in the one shipped file, rather than as Go code per language.
  That keeps language facts in the table alone.
- Each key the preset names replaces the hub file's value, and a module it does not name is left alone.
  So the verb fits a new hub, and running it on a set-up hub resets those keys only.
- The preset sets no farm key. `gate.farm.enabled` belongs to pairing a farm, not to the language.
  `gate.farm.toolchains` names languages besides the hub's own, so a TypeScript hub never needs `typescript` there.
- The other gate keys keep the template's tiers and scopes, which already match the guides' recommended keys bar `webster`.
- The dotnet, go and none rows hold no preset.
  A .NET hub's tier names its own test projects and solution, and a Go hub's tiers are its own,
  so no setup fits every hub of those rows.
- A tier's `all_targets` cannot be known for every project.
  The preset writes the guide's default (`src tests`, `tests`), and the guides tell the operator to set it.

## Tests

- `TestApplyPreset` (`internal/configcli`, tier 0) writes each shipped preset into a hub fixture.
  It checks that the gate config then loads under the preset's row with the guide's build and `tier0` commands,
  webster at scope `diff`, and the language's lens set.
  Its rows also cover each refusal and the stop at an uncommitted module.
- `TestParse_APresetKeepsItsOrderAndRendersEachValueForAConfigSet` pins the parsed order and the flow rendering.
  `TestParse_RefusesAMalformedTable` gains a row for each preset refusal.

## Merge danger

**Door:** two-way
**Blast radius:** config
