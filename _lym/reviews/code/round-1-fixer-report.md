---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "Fixed as proposed, plus two cases the proposal did not cover: a target with no directory at all (a C# or Python symbol, since quarry's UnitPath returns no path for them) also counts as unknown and widens, and a target whose unit is a regular file with no extension is matched as that file instead of failing the directory read."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
---

## Changes

Commits: `4698e9e96` (F3), `6eee3d270` (F6), `1f46af8da` (F8), `8a959727e` (F1, F2, F4, F7, F9, F10, F11, F12), `6c8fa4008` (self-check fixes).
The last `lym gate test --guards --tier 0 --tier 1` call before the last commit passed.

- F1: `cardSeeds` keeps every seed for a row that lists no source extension.
- F2: `cardTargetFiles` lists the files of a symbol's directory for `input_paths`.
  `writeCardPlan` takes the target, and the mixed Go and dotnet step has a case for a Go symbol card.
  The unverified fact holds: `writeCardPlan` writes a plan with the target `lib#One`, and the gate accepts it.
- F3: `seedOfOtherLanguage` names a language for a member symbol only.
- F4: `testedLanguage` is now `Config.TestedLanguage`, and `covers` compares it.
- F6: a `default` case fails a tier whose own file selects nothing without saying so.
  The unverified fact holds: every shipped derivation passed it on the bare source file.
- F7: `8a959727e` carries both `Loosened-Check` trailers, each with a measured cause.
  With the `internal/rustimpact/` entry out, the literal scan reports `internal/rustimpact/derive.go:30` and `Cargo.toml`.
  With the removed `computeScope` call put back, the test panics with a nil pointer dereference in `parentMergeBase`, so the call stays out.
- F8: the language-table rule names the gate extras case.
- F9: `docs/languages.md`, the `computeScope` comment and `internal/gatecli/doc.go` state the `--card` exception.
- F10: the marked refusal and both `--guards` refusals ask for a tier of the go row.
  The `scopeKind` flag is renamed to `guardsRefusalIsConfig`, since both `--guards` refusals now name the same way forward.
- F11: the listed places are reworded, and so are two more sentences of the same kind in `internal/gatecli/doc.go`.
- F12: `8a959727e` carries the `Root-Cause` trailer.

### Red-checks

Each was run with the covered code broken, failed as listed, and passed again once restored.

- `TestKindRegistries_CoverEveryDeclaredKind` (F1): the `none` hub got empty shares for a card on a Go symbol.
- `TestGateTest_ScopeFlows`, the mixed Go and dotnet step (F2): tier1 did not run.
- `TestCardSeeds` (F3): `Makefile#` was seeded with the language `go`.
- `TestLoadConfig/covers_a_tier_that_counts_another_language's_tests` (F4): the config loaded.
- `TestComputeScope_JudgesAChangePerLanguageInAHubOfEveryRow` (F6): with the Python diff derivation returning the empty scope, the new case failed.
- `TestMarkedScoperRefusal` (F10): the old wording did not match.
- `TestPlanTierRuns/refuses_--guards_under_the_dotnet_scoper` (F10): the old wording did not match, and again after the self-check reword.

## Self-check

- fix-code-correctness, LOW, comments leave out the card target with no directory: fixed as proposed.
- fix-code-consistency, MEDIUM, a dotted C# or Python unit is read as a file: disputed, see below.
- fix-code-consistency, LOW, more comments tie Go's extras to the hub's row (`run.go`, `tierrun.go`, `internal/gateslot/doc.go`, `hardenwiring.go`): fixed as proposed.
- fix-code-consistency, LOW, `stepsdoc.go` says the `go` scoper is needed: fixed as proposed.
- fix-code-consistency, LOW, `doc.go` omits that a row with no source file skips no symbol: fixed as proposed.
- fix-proposal, LOW, `doc.go` claims a package directory for every symbol: fixed as proposed, with the first line above.
- fix-proposal, LOW, `internal/gateslot/doc.go` says a tier covers only tiers of its own language: fixed as proposed.
- fix-proposal, note, the plain `--guards` refusal offered no scoper to set: fixed as proposed.

All three forks returned a report.

## Disputed

No review finding is disputed.

- Self-check, fix-code-consistency MEDIUM, ground `premise false`.
  It says `RefFile` returns a unit such as `shapes.circle` as a file.
  `refUnit` returns not-ok as soon as `Glyph.UnitPath` does (`internal/planparser/targetdirs.go:546-550`),
  and quarry `glyph/unitpath.go:26-27` returns no path for C# and Python,
  so `hasFileExtension` never sees such a unit and `cardTargetFiles` marks the target unknown.

## Deferred

Nothing deferred.

## Handed to the parent

Nothing handed over.

## Rulings

No parent ruling reached this round.
