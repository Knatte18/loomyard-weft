---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

# Fixer-report, round 1

## Changes

- F1, commit `83456c371`:
  `scopeKind` in `internal/gatecli/scopekind.go` gains `namesUnrunNestedModules`, set on the `langtable.ScopeWhole` entry alone.
  `nestedModuleDirs` in `internal/gatecli/nestedmodules.go` now fills `unrun` only when that field holds,
  fills `nested` under Go's extras as before, and returns two empty maps without reading any `go.mod` for every other row.
  Its doc comment names the scope kind that sets the field.
  `doc.go:233-235` is unchanged.
- F2, commit `78405e4c7`:
  in `internal/gatecli/farmchoice_test.go` the refusing fake returns up with a zero `since` on every reading but the second, which refuses.
  `refusedAt` and its assignment are gone, and the `farmAfter` comment and the comment above the switch match.
  Red-checked: with `errors.As(again.err, &refusal)` in `lostBriefly` made inert (`&& false`),
  `TestPlaceTier_FarmRequestLostWithTheFarm/AKeptOffRunKeepsAPeerWhoseRefusalReachesTheReportLate` ran and failed.
  `farmchoice.go` was restored, and `git status` shows it unmodified.
- F3, commit `b733334aa`:
  a step of `TestGateTest_ScopeFlows` in `internal/gatecli/scopes_integration_test.go` writes the none scoper over a root `go.mod` that replaces `./nested`,
  runs a whole run, and asserts one `./...` invocation and the stdout text `so they stay untested: nested;`.
  The notice lands on stdout in that harness, as the sibling steps' assertions show.
  Red-checked: with `namesUnrunNestedModules` removed from the `ScopeWhole` entry the step ran and failed on the missing text;
  the flag was restored and the step passes.

`lym gate test --guards ./internal/gatecli` passed after the changes.
The last edits, which only rewrapped two comments, were checked with `go vet` and `lym loom lint-comments`, which reports ok.

## Self-check

- fix-code-correctness: reported, no findings.
- fix-code-consistency: reported, no findings; one LOW the lens itself marked no action, on the `ScopeWhole` doc line in `internal/langtable/langtable.go`, which names no unrun-module notice.
  Disposition: disputed in effect, not raised, since a symbol comment names no other symbol's behaviour.
- fix-proposal: reported, no findings; one narrow F2 read order it could not show to fail, raised as no finding.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
