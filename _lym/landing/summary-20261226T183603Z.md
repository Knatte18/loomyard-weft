# Judge and set up every language of a hub, not only the first

In a hub of several languages, two steps still knew only the language `gate.scoper` names:

- `gate red-first` counted a fix tested in another language as having no test.
- A second `config preset` overwrote the first language's scoper, build step and `tier0`.

Both now work for any combination of the rows in `internal/langtable`, whichever row `gate.scoper` names.
The code that chooses between languages names none of them.
Tests go over every row of the table, so a new row is covered with no edit.

## Red-first per language

Each language that a changed file may hold a test of runs once, through the gate key's tiers of that language and its row's red-first kind.
The call prints one verdict. The first of these that any language ends with decides:

1. a red test (exit 0)
2. a refusal (exit 1)
3. tests that cannot be judged (exit 5)
4. only green tests (exit 3)
5. no test (exit 4)

A red call lists the languages it did not judge, with the reason, under `unjudged`.
A language is unjudged when its row has the red-first kind `none`, or when the key lists no tier of it.
A hub of one language gets the same exit codes as before.

## A preset beside another language

In a hub that has another language, `config preset <language>` now adds a tier with its own `scoper` and `build`.
The first language's scoper, build, tiers, gate scopes and inert paths stay as they are.
Lists such as `lenses.lens_set`, `language.skills` and `gate.refuse_raw` keep their entries and gain the preset's.
Running the preset again rewrites the same tier and adds none.
A new hub gets the preset as before.

`docs/languages.md` has a new section on setting up such a hub, with the languages in separate folders or mixed in one.

## Design decisions

- Unjudged tests win over green ones, and exit 5 passes the red-first gate.
  A Go fix whose Go tests are green on the base therefore passes when the change also touches Rust code, since the Rust tests might be the red ones.
- For a row that lists no source extension, such as `none`, any changed file counts that is neither inert nor another language's code.
  In a Go hub with a `none` tier, a change to `go.mod` is enough to make the call unjudged.
- The preset lists the new tier under each gate key that lists the hub's lowest tier, so that landing runs it.
  Keys of scope `marked` are left out, and so is `harden-live`, whose copies run one tier.
- The new tier's number is above every declared one and is never 3, which is kept for a billed tier.
- `gate.inert_paths` is not extended for a further language, since that would also loosen the first language's gate.
  The guide tells the operator to check it.
- The preset now reads the hub's gate config first, so it refuses to write when that config does not load.

## To check by hand

- None of the new or changed tests has been run by the author; the code was compiled, vetted and linted.
  They are in `internal/gatecli` and `internal/configcli`.
- `TestGateRedFirst` covers a Go test as the second language of a Python hub.
  No test runs real Python, TypeScript or C# tests as a hub's second language.
- The commands in the new section of `docs/languages.md` have not been tried on a real hub.

`TestJoinRedFirstReports_OneLanguageDecidesForTheCall` is the one new top-level test; no existing test covered how the languages' results are joined.
The other cases extend `TestKindRegistries_CoverEveryDeclaredKind`, `TestGateRedFirst` and `TestApplyPreset`.

## Merge danger

**Door:** two-way
**Blast radius:** gate
