# Write a language's starting hub config with `lym config preset`

A new TypeScript hub, cloned from a repository holding `package.json`, `package-lock.json` and vitest tests,
starts with `gate.scoper: none` and no tiers.
Until now the operator copied the scoper, the build step, a whole `tier0` block, the inert paths, `refuse_raw`
and `lenses.lens_set` by hand from the language's setup guide.
A row of the language table may now hold a `preset`: the config a new hub of that language starts from.
`lym config preset <language>`, run from the hub's prime, writes that preset into the hub's default layer.

## What changes

- `internal/langtable`: a row may hold a `preset`, a mapping of config module names to dotted keys and their values.
  The parser keeps the file's order and renders each mapping or list as one flow YAML value,
  in the form `lym config <module> --set` takes.
  It refuses a preset that is not a mapping, a module with no key, a module or key named twice, a null value,
  and a quoted top-level scalar, since a config set reads a scalar as its bare text.
  A text YAML cannot hold unquoted is written as a `|-` block scalar.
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
  A module whose commit landed but whose push failed counts as written:
  the verb goes on, and the answer's `notice` field carries each push error.
  `setHubWide` is split so the verb reuses its write and commit (`writeHubWide`, returning a `hubWrite`)
  without the per-module envelope; `--set` and `--edit` answer as before.
- Docs: `docs/languages.md` describes the preset and adds it as a step in adding a language.
  The two hub guides gain a "The preset" section, and `docs/python-hub.md`'s intro now lists `lenses.yaml`.
  `docs/overview.md` and `internal/configcli/doc.go` describe the verb.
  The TypeScript trial report's preamble and index entry record the hub setup finding as acted on.

## Design decisions

- The preset lives in the language table, as data in the one shipped file, rather than as Go code per language.
  That keeps language facts in the table alone.
- Each key the preset names replaces the hub file's value, and a module it does not name is left alone.
  So the verb fits a new hub, and running it on a set-up hub resets those keys only.
- The preset sets no farm key.
  `gate.farm.enabled` is set as part of pairing a farm (`docs/gate-farm.md`, Pairing),
  and `gate.farm.toolchains` depends on the hub's farm, not on its language row.
- The other gate keys keep the template's tiers and scopes, which already match the guides' recommended keys bar `webster`.
- The dotnet, go and none rows hold no preset.
  A .NET hub's tier names its own test projects and solution, and a Go hub's tiers are its own,
  so no setup fits every hub of those rows.
- A tier's `gate.tiers.<tier>.all_targets` cannot be known for every project.
  The preset writes the guide's default (`src tests`, `tests`), and the guides tell the operator to set it.
- A failed push does not stop the verb, since the commit has landed and stopping would leave every later module unwritten
  on a hub whose push keeps failing.
  The notice carries the push error as it stands rather than promising the next board sync pushes it,
  since the way forward depends on the failure's class.

## Tests

- `TestApplyPreset` (`internal/configcli`, tier 0) writes each shipped preset into a hub fixture.
  It checks that the gate config then loads under the preset's row with the guide's build and `tier0` commands,
  webster at scope `diff`, and the language's lens set.
  Its rows also cover each refusal, the stop at an uncommitted module, and a failed push that does not stop the preset.
- `TestParse_APresetKeepsItsOrderAndRendersEachValueForAConfigSet` pins the parsed order and the flow rendering.
  `TestParse_RefusesAMalformedTable` gains rows for a preset that is no mapping, a module with no key,
  a module or key named twice, a key with no value and a quoted scalar.
  The refusals of a module or key with no name and of an alias have no row.

## To check by hand

- The verb has not been run against a real hub; only the fixture in `TestApplyPreset` exercises it.
  Run `lym config preset typescript` from a new hub's prime and confirm the commits and the loaded gate config.
- `internal/configcli/preset.go` (help text) and `docs/languages.md` (The preset):
  check that a config key named there is written in full, as `gate.tiers.<tier>.all_targets`, never bare.
- `internal/configcli/preset.go`, `applyPreset`: a `*fabricengine.PushFailedError` counts the module as written.
  Confirm that `newHubCommit` in `hubwide.go` returns that error only after the commit has landed.
- `internal/langtable/languages.yaml`: neither preset sets a farm key, though the TypeScript trial listed the farm keys
  among what the operator copies by hand.
  The omission is deliberate, for the reason under Design decisions; confirm the hub guides' farm sections still cover it.
- A `|-` block scalar holding `null` or a number is still read as its bare text; no shipped preset holds one.

## Merge danger

**Door:** two-way
**Blast radius:** config
