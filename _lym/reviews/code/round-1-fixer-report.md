---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "made as proposed, and a `X.Long` value is also skipped when a local name hides the import X, which the proposed importedPath test alone would measure as a package constant"
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "calls are restricted to the scope that declares the variable holding the literal, not to the outermost function around the literal, which would drop the calls of a package variable set inside one function"
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

# Round 1 fixer report

## Changes

- **F1** (fixed differently): a sink with no recognised call is measured where it is set, a package constant named `Long` is read,
  and `helpWrites` reads assignments to `.Long`; an operator other than `=` or a multi-value assignment counts as unknown.
- **F2**: a parameter the function sets again is not known whole.
- **F3**: each `partly_read` line carries the bytes read and the cap; the `lint-limits` help and the darn stencil say what to do with one.
- **F4** (fixed differently): `localValues` moved to `internal/helplint/bindings.go` and matches names by block scope.
- **F5**: `goModuleOf` gives `errNoGoModule` only for no tier or no go.mod inside the worktree.
  Checked first: `redfirst_integration_test.go` asserts the words `holds no go.mod naming a module inside the worktree`, which are kept.
- **F6**: the blast radius is `gate`; `lym loom validate-description` passed.
- **F7**: a star width or precision leaves a formatted text not known whole; the pattern also covers an indexed star.
- **F8**: the gateslot package doc names `TestCountRiseText`.
- **F9**: the three log messages lost their `gate test: ` prefix. Checked first: no test asserts them.

Commits: one for F1, F2, F3, F4 and F7, one each for F5, F8 and F9,
and a later one for the two self-check fixes to F4 and F1.

Gate: `lym gate test --guards` over the changed packages passed,
and so did the tier1 run of `TestGateRedFirst`, `TestBudgetFindings_OverAHubsBranches` and `TestLintVerbs_OverPlainRepositories`.
F5 got no new test.

Red checks, all rows of `TestLintReportsEachHelpTextOverTheDeclaredCap`:

- "a package constant named Long, an assigned field and a filler with no call" failed with the no-call fallback broken,
  and again with the `.Long` pre-filter and the hidden-import check broken.
- "a parameter set again and a width an argument gives" failed with the reassignment check broken,
  and again with the star width check broken.
- "a name and a closure of the same name declared elsewhere" failed with the closure call restriction removed,
  with the block scopes broken, and with a package variable's calls restricted.

The existing row "a part known only at run time counts nothing" changed only to the new `partly_read` line.

## Self-check

- fix-code-correctness, LOW, no row covered the `.Long` pre-filter: fixed (the assignments moved to a file with no `Long:`).
- fix-code-correctness, LOW, calls of a package variable's literal rejected: fixed (merged with the next line).
- fix-proposal, MEDIUM, F4 drops the calls of a package variable set in `init`: fixed, with a case in the closure row.
- fix-proposal, LOW, a local name that hides an import makes a copy measured: fixed, with a case in the constant row.
- fix-code-consistency: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings
