# Let a gate tier name its own language and build step

A hub could hold tests of one language only: `gate.scoper` and `gate.build` applied to every tier.
A tier in `gate.yaml` may now set `scoper` and `build` itself.
A tier that sets neither takes `gate.scoper` and `gate.build`, so the gate runs of a hub of one language stay as they were.

## What changes

- **Languages.** The hub's languages are derived, and no key lists them:
  the row of `gate.scoper` first, then each other row a tier names, in tier order.
  `covers` across two languages is refused when the config loads.
- **Scope.** The hub's scoper narrows only the tiers of its own language.
  A tier of another language runs whole on a computed, `--base` or `--card` call,
  and not at all when the change touches only files `gate.inert_paths` matches.
  It gets none of the steps the hub's row adds, such as guard tests, held tests and Go notices.
  Guard tests under such a tier's number are named on stderr as left unrun.
- **Builds.** A call runs each distinct build once, told apart by command and directory.
  A failed build blocks only the tiers with `shared_build` that use it.
  Two steps with one command and directory must agree on `env` and `timeout_min`, or the config is refused.
  The green record counts a tier's own build.
- **Red-first.** Only the key's tiers of the hub's language run the changed tests, and a key with none of them exits unjudged.
  When a checkout run finds no installed packages, each distinct build of its tiers runs once in the worktree first.
- **Unused imports.** A removal is checked with each distinct build of the languages it touched.
  It is put back for every language when one of them fails.
- **Prompts.** Each tier line that writers are given ends with the tier's language, also on a hub of one language.
  A hub of several languages gets a line listing them.

`pattern/PATTERN-language-table.md`, `docs/languages.md`, `docs/overview.md`, `docs/dotnet-hub.md`
and the `gate.yaml` template say the same.
The study `docs/research/hub-several-languages.md` records which of its tasks are done.

## Design decisions

- No code that chooses between languages names one: each choice about a tier reads that tier's row of the language table.
- When tier0 is of another language, the lowest tier of the hub's language gives the directory whose `go.mod` and guard tests are read.

## Left as it was

- Scope, red-first and gate extras are not yet worked out per language.
- A tier of another language sent to the farm still goes there under the hub's farm language.

## Tests

No test was run: the changed packages were vetted, and the comment and limit lints pass.
Run the tests of `internal/gateslot`, `internal/gatecli`, `internal/unusedimports`, `internal/loomcli` and `internal/verifytree`,
the integration tests included.

There is no new top-level test function; the cases are rows and checks in existing tests, with one new file of code they cover, `tierlanguage.go`.
`TestConfig_LanguageRowReads` and `TestKindRegistries_CoverEveryDeclaredKind` go over every row of the shipped table,
each as the hub's own beside a tier of every other one, so a new row is covered with no edit.
No test covers a farm run of a tier of another language with a real toolchain,
nor a removal of unused imports in two languages at once, since one row alone names an import remover.

## Merge danger

**Door:** two-way
**Blast radius:** gate
