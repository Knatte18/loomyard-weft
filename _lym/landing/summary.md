# Judge red-first tests per language and add a language to a hub

A hub of several languages gets two things it lacked.
A fix tested in another language than the one `gate.scoper` names no longer counts as having no test,
and a second `lym config preset` no longer overwrites the first language's gate settings.
The check works for any combination and number of languages,
and the preset adds any language that has one beside whatever others the hub has.
The code that chooses between languages reads the rows of `internal/langtable` and names none.
`TestApplyPreset` adds every preset to a hub of each row, and `TestKindRegistries_CoverEveryDeclaredKind`
checks red-first's choice for each row, so a new row is covered with no test edit.

## `lym gate red-first`

The check runs once for each language a changed file may hold a test of, through the gate key's tiers of that language.
The results are joined into one envelope, and the first of these that any language has gives the exit code:
a red test, a refusal, tests the check cannot judge, green tests, no test.
A red run lists the languages it did not judge under `unjudged`.

Tests the check cannot judge outrank another language's green or missing tests, so such a fix passes the red-first gate.
This is accepted:
the reverse order would hold a fix whose real test is in a language the check cannot judge, as having no test.

## `lym config preset`

In a hub that has another language, the preset's language gets tiers of its own, each with its `scoper` and `build`.
The new tier is also listed in each gate key that runs the hub's lowest tier, directly or through a covering tier,
except keys of scope `marked`, such as `upkeep`, and `harden-live`.
A manual tier and the billed tier's number are never reused.

The other languages' tiers and builds stay as they are, as does `gate.inert_paths`,
and lists such as `lenses.lens_set` and `language.skills` gain the new entries.
A single-value key of another module, such as `shuttle.deny_python`, is still written and acts on the whole hub;
the envelope names those keys.

`docs/languages.md` says how to set up such a hub, with the languages in separate folders or mixed in one.

## To check by hand

No test covers these:

- `internal/configcli/preset.go`, `applyPreset`:
  the envelope message of a preset added beside another language should name the keys set for the whole hub,
  such as `shuttle.deny_python`.
- `internal/gatecli/redfirstcheckout.go`, `ensurePackages`:
  when a further language's build makes no packages, the refusal should name that tier's build.

## Merge danger

**Door:** two-way
**Blast radius:** gate
