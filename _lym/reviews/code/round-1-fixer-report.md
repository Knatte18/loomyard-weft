---
dispositions:
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

# Round 1 fixer-report

F1 and F3 are `decision`-class and sit with the parent; no ruling on either reached this round.

## Changes

- **F2** (`4e716c9cd`): `nodeDistToolchain.dependencyProgram` returns `"npm"`, matching its doc line, so `DependencySource.run` runs npm instead of a program named after the row.
- **F4** (`4e716c9cd`): `nodeDistRoot` checks the system roots before the base-name shim check; the layout check stays last.
  Its doc now leads with the system-root refusal, whatever name the program resolves to there.
  Regression row `ADebianNodeReachedThroughItsAlternativesLink` (`/usr/bin/nodejs`) added to the root table test.
  Red-checked: with the old check order, the row failed with the shim cause instead of "where a system package installs node".
- **F6** (`4e716c9cd`): the stream subtest moved into `TestWriteToolchainRoot` in `internal/farmlisten/provision_test.go` as `ANodeDistributionKeepsNodeAndNpmAlone`, building its own root with `writeNodeDist`.
  `nodeTable` and `writeNodeDist` stay in `node_test.go` as file-level fixtures.
  `node_test.go` keeps only the root table, renamed `TestNodeDistRoot` since it no longer covers the send, and its file header now says it also holds the shared fixtures.
  Red-checked: with `bin/npm` removed from `keptNodeDistEntries`, the moved subtest failed with `bin/npm` missing from the stream.
- **F5** (`6b6126295`): dropped `TestDeriveSeeds` and the rows `DeletedFile_SelectsTestsStillImportingIt`, `NoTestReaches_NoTestFile` and `SourceOutsideDir_Whole` from `TestDeriveChanges`.
  The toy fixtures `app/lib/lonely.x` and `app/lib/gone.test.x` served only those rows and went with them; the unused `context` import was dropped too.
  On the unverified note: no remaining assertion moved or widened, and `internal/pythonimpact/derive.go:49` confirms `DeriveCards` runs through `importimpact.DeriveSeeds`, so pythonimpact's `TestDeriveCards` rows cover the dropped seed cases.
- **F7** (`def5af35c`): `DeriveSeeds`' doc now says its naming-nothing fallback calls a seed's name a module; the fallback text is unchanged.

The farmlisten, importimpact and pythonimpact tier-0 gates pass, and `lym loom lint-comments` is clean against the merge base.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set, LOW, F7's package-doc twin at `internal/importimpact/doc.go:27`: disputed, premise false.
  That line lists the conditions under which a derivation goes whole ("A derivation returns the Whole scope, with the reason, when: ... a seed names neither a file nor a name") and states no reason text, so it says nothing the "module" wording contradicts.
  The wording fact is stated once, in `DeriveSeeds`' doc.

## Disputed

None of the review's findings.

## Deferred

None.

## Rulings

None.
