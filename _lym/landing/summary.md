# Add an opt-in `tiers` lint step that checks changed test files

A test file that breaks the test tier rule was caught only by `TestTierTags_OneTierPerTestFile`,
which scans the whole tree at landing.
A gate key can now list a `tiers` lint step that checks just the `_test.go` files the working tree changes,
so a break can be caught on the card that introduces it.

Closes #307

## What changes

- A new package, `internal/tierlint`, holds the per-file tier check that lived in `cmd/lym/tiertags_test.go`.
  `FileFailure` checks one source, and `Lint` checks the test files changed against a base, untracked files included.
- `gate.gates.<key>.lints` accepts `tiers` beside `comments` and `pattern`,
  and `lym gate test` runs it as a failed run labelled `lint tiers` when it finds something or cannot run.
- A new verb, `lym loom lint-tiers [--base <commit>]`, runs the same check on its own.
- The whole-tree guard calls `tierlint.FileFailure`, so the two checks share one rule.
  `impactset.BuildConstraint` and `tierlint.TestFunctions` are exported for this and for the other tier guards.
- The card gate-fix and implementer stencils name the new verb,
  and `docs/overview.md`, `PATTERN-test-speed` and `PATTERN-gate-slot` describe the step.

## Design decisions

- **Opt-in, in no template key.**
  The rule holds only where tests select their tier through `tiergate.Require`,
  and would fail changed test files in any other Go repository.
- **Meant for the `card` key.**
  A lint step compares the working tree with HEAD, so on a key that runs after the commits it finds nothing.
- **The landing guard stays.**
  It remains the backstop over the whole tree; the lint step sees only changed files.
- **Same skipped directories as the whole-tree scans.**
  `Lint` ignores paths under a `testdata` directory and under `.git`, `_lym`, `.lym`, `_mill`, `.scratch`,
  `.wiki` or `_raddle`.
  It keeps its own list, since a production package cannot import the test kit that holds the scans' one.

## To do and check by hand

- Turn the step on: the diff enables it nowhere.
  After landing, add `tiers` to `gate.gates.card.lints` (`lym config gate`) in each hub that should run it.
  Until then, a break in this repository still surfaces only at landing.
- Confirm by reading the parity list in `pattern/PATTERN-gate-slot.md`:
  the `tiers` bullet follows the sentence naming `loomshed.NewVerifyGate` as the `pattern` pair's third caller,
  so that sentence stays with its pair.
- Confirm the config-load coverage in `internal/gateslot/config_test.go`:
  the row "a key's lints load in order" loads `[pattern, tiers, comments]`,
  so dropping the acceptance of `tiers` in `decodeGates` fails it.

## Merge danger

**Door:** two-way
**Blast radius:** gate
