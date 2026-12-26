# Read every language of a hub in the guard, caches, lenses and plans

A hub can hold tiers of several languages, but the places below read only the language `gate.scoper` names.
Each now reads every language of the hub, or of the plan, from the rows of `internal/langtable`,
so any combination of rows works, whichever of them `gate.scoper` names.

## What changes

- **Shell guard.** A run session may call the interpreters of every language of the hub.
  `shuttle.deny_python` still applies.
  A hub with a language that lists no source extension, such as a tier with `scoper: none`,
  or a scoper that names no row, has no foreign-script guard at all.
- **Session settings.** Every language's settings are exported.
  Where two set one name, the earlier in the hub's order wins, and `env.yaml` still beats both.
- **Build cache trim.** The daily trim and `lym cleanup` trim the cache of each language.
  The `buildcache` segment of `lym cleanup` now reports a `caches` list.
- **Machine setup.** `lym machine setup` checks the programs of each language.
- **Review lenses.** `lenses.lens_set` takes a list, as in `[go, python]`, and a single name still reads.
  Under a list, each layer's lenses cover only files of its language, and the base lenses every other file.
- **Plans.** Each glyph is read in its own file's language, so a plan over two languages needs no `language: none`.
  A card that changes a member of another language than the plan's names a source file of that language,
  under `Uses` when it does not change the file.
  `contracts/specs/loom-plan-spec.md` gives the order in which a glyph's language is chosen.
  The checks that read Go code now run in every plan that names some, a C# or Python plan included,
  so such a plan that passed before can now be refused.
- **Test files.** The landing's merge fixer judges whether a source file is a test file by that file's own language.

## Design decisions

- The foreign-script guard is dropped, not narrowed, when the hub has a language the table cannot describe:
  its interpreters cannot be told apart from foreign ones.
  A Go hub that adds a `none` tier therefore loses the refusal of `perl`, `ruby`, `php` and `node` that it has today.
- A member such as `build.rs#main` in a Python or C# plan is read as a dotted name unless a card names `build.rs`,
  since it has the same shape as the Python module member `app.rs#load`.
- A missing root file such as `README.md#` goes unreported on a card that also names a C# or Python file,
  since it has the shape of a namespace or module there.

## To check by hand

The first six points have tests in this change; they are the places where reading several languages is subtlest.

- `internal/planglyph/languagemismatch.go`:
  a Go plan that creates a Go file by path and edits a file of another language passes without `plan-language-mismatch`.
- `internal/planparser/reflanguage.go`, dotted units:
  `app.rs#load` in a Python plan is read as a Python module member, not as a member of a Rust file.
- `internal/planparser/reflanguage.go`, self glyphs:
  in a Go plan, `Glyphchain.Sharp#` is no missing path when its card names a C# file.
- `internal/planglyph/resign.go`:
  a re-sign arrow is accepted under any language that can read it, not only the first.
- `internal/shellguard/foreignscript.go`:
  one `none` tier lifts the guard for the whole hub, as the design decision above says.
- `internal/machinecli/setup_integration_test.go`:
  the setup report is tested over every row of the language table.
- `internal/shellguard/rows.go`, the Python refusal, the `deny_python` comment and the `lym config` help:
  their wording describes all the hub's languages.
- `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` in `cmd/lym` was changed and has not been run.
  Run it with `go test ./cmd/lym -run '^TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet$'`.

## Merge danger

**Door:** two-way
**Blast radius:** planparser
