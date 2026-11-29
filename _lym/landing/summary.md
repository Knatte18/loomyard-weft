# Check each card's changed test files against the tier rule pre-commit

`TestTierTags_OneTierPerTestFile` in `cmd/lym` enforces the test tier rule of `PATTERN-test-speed`:
every test function opens with `tiergate.Require` naming its tier, one file names one tier,
and no build constraint names a tier tag.
It is marked `//lym:only parent-align finalize`, because it scans the whole tree and needs `cmd/lym`'s test binary,
which is too costly for the per-card and per-batch gates.
So a card that breaks the rule passes every gate of its implementation run,
and the break shows up only at the landing gate, where a fixer session and a second landing run have to clear it.

The rule holds file by file, so checking only the files a change touches is enough to catch a card's own break.
This change runs that check early as a cheap in-process gate lint step, and keeps the landing guard as the whole-tree backstop.

## What changes

- **`internal/tierlint`** (new) holds the rule's one check, moved out of `cmd/lym/tiertags_test.go`:
  - `FileFailure(rel, data)` checks one file's source and returns its failure line;
  - `Lint(worktree, base)` runs `FileFailure` over the `_test.go` files the working tree changes against `base` (HEAD when empty).
    Uncommitted edits and untracked files count.
    It skips deleted files and anything under a `testdata` directory;
  - `TestFunctions` is exported for the other `cmd/lym` tier guards, which used the same helper.
- **The guard** `TestTierTags_OneTierPerTestFile` now calls `tierlint.FileFailure` and is otherwise unchanged:
  it still scans the whole tree at Parent-Align and Finalize.
  Its fixture table moved to `internal/tierlint` as `TestFileFailure_FixtureSources`.
- **The gate lint step `tiers`** (`gateslot.LintTiers`) joins `comments` and `pattern`.
  `runLints` runs `tierlint.Lint` against HEAD, and config load now accepts the new name.
  Listed on the `card` key, it runs before each card's commit, over that card's edits.
  The `batch` key is the wrong place for it: lint steps diff against HEAD, and the cards are already committed when the batch gate runs.
- **`lym loom lint-tiers [--base <commit>]`** is the step's self-check verb.
  It follows the parity rule of `PATTERN-gate-slot`, where a gate step and its verb call one function.
  The implementer and card-fixer stencils name it beside `lint-comments` and `lint-pattern`.
- `impactset.buildConstraint` is exported as `BuildConstraint` for the moved check.
- Docs: `PATTERN-test-speed` (enforcement, the `card` key row, and the rule that a per-file landing guard may also run as a lint step),
  `PATTERN-gate-slot` (the new parity pair), `gatecli`'s package doc, the gate template's comment and `docs/overview.md`.

## Design decisions

- **A lint step, not a wider `//lym:only` marker.**
  Adding `batch` to the guard's marker would build `cmd/lym`'s test binary and scan every test file on each batch.
  The marker exists to avoid exactly that cost.
  The lint step reads only the changed files, needs no test binary, and runs at the card, which is earlier than the batch.
- **Opt-in per hub.**
  The template lists `tiers` on no key.
  The rule holds only in a repository whose tests choose their tier through `tiergate`.
  In any other Go repository, the step would fail every changed test file.
  For this repository's hub to get the early check, add `tiers` to `gate.gates.card.lints` with `lym config gate` once this lands.
  A tuned `card` entry keeps the template's other values.
- The other whole-tree guards of `cmd/lym` stay at landing only.
  A per-file guard among them can move to a lint step the same way.
  `PATTERN-test-speed` now records that route.

## Testing

- `TestFileFailure_FixtureSources` (tier0) carries the old fixture table unchanged.
- `TestLint_ChangedTestFiles` (tier1) runs `Lint` against HEAD and against an older base.
  The working tree edits, adds, deletes and leaves test files, and also holds a `testdata` fixture and a non-test file.
- `TestRunLints_TierRule` (tier1) pins the `lint tiers` failed run: its label, outcome, way forward and finding.
- `TestLintTiersCmd_OverARepository` (tier1) pins the verb's exit code and findings envelope, with and without `--base`.
- Rows in `TestVerbUsesLightweightWiring` and the arm-seed table cover the new verb; the config refusal row names the new lint.
- `go vet` passes on every touched package, and the comment and PATTERN lints pass.
  The test suites themselves run in the verify step after this description.

## Merge danger

**Door:** two-way
**Blast radius:** gate
