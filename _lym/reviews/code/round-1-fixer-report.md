---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The row is in a new internal/typescriptimpact/derive_integration_test.go at tier 1, not in derive_test.go, whose tests are tier 0 and make no git repository."
  - id: F7
    disposition: fixed
---

## Changes

Commit `898408241` (F1, F2, F3, F4):

- F1: a template with no substitution lexes as `tokenTemplate` holding its text, which only `import(...)` and `require(...)` accept.
- F2: a `/` after `<` divides, so a JSX closing tag opens no regular expression.
- F3: `readChain` ends a cycle through the set of files on the current extends path; `visited` still records every file read.
- F4: a `${configDir}` in a `paths` target or `baseUrl` of the chain makes the derivation run whole, naming the file.
- `doc.go` and the change summary describe F1 and F4.

Commit `21dd1cc59` (F6): `TestDeriveDiff_TreeSettingTurnsANarrowingDiffWhole` drives `DeriveDiff` over a committed workspaces tree.
The git fixture is `gitkit.Git` over `plankit.Repo`, as the Python reader's diff test uses.

F7 and the self-check's finding are edits of `_lym/landing/summary.md`, which `lym loom validate-description` accepts.

Red check, with all covered code broken in one tier 1 run, each test failing on its own break:

- `TestReader_Imports/TemplateArgumentWithNoSubstitution`: no specifiers, with `tokenTemplate` not accepted.
- `TestReader_Imports/JSXClosingTagOpensNoRegularExpression`: no specifiers, with `<` dropped from the list.
- `TestDeriveChanges/BaseSharedByAnExtendsList_AppliesAgainThroughTheLaterEntry`: `test/alias.test.ts` missing, with the path entry never removed.
- `TestDeriveChanges/ConfigDirInAPathsTarget_Whole`: another fallback reason, with the `${configDir}` check disabled.
- `TestDeriveDiff_TreeSettingTurnsANarrowingDiffWhole`: a narrowed scope, with `withTreeFallback` dropped from `DeriveDiff`.

The restored tree passes tier 1 on `./internal/typescriptimpact`.

## Self-check

- fix-consistency, LOW, the summary's Tests bullet left stale: fixed.
- fix-code-correctness: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings
