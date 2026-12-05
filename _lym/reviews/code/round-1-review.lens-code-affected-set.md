```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change, list what reads, calls, asserts or describes it, and flag any of those the diff leaves wrong.

**Affected set per change**

- **`commentlint.Lint` and `LintCommitRange` take an `extensions` argument.**
  - Covered: callers `gatecli/failurereport.go` `runLints`/`runKeyLints`, `loomcli/lintcomments.go` and `loomshed/verifygate.go`.
  - Covered: test `commentlint/lint_integration_test.go`, which gains a `.cs` step.
  - Covered: docs `commentlint/doc.go` and the `lint.go` doc comments.
  - Covered: the `lint-comments` Long help.
  - Not covered: `docs/overview.md:1477-1479` and `internal/gatecli/doc.go:629-632` still describe the lint as running on every hub (finding 1).
  - Not wrong: `pattern/PATTERN-gate-slot.md:66-68` names the functions, which are unchanged. The darn and gatefix stencils (`darn-fragment-make-change*.md`, `gatefix-*.md`) tell the writer to run `lym loom lint-comments`. On a hub without Go's extras that call now finds nothing, which is harmless.
- **`gateslot.Config.CommentLintExtensions`, and the comment lint joining the `go` gate extras.**
  - Covered: `langtable.go` `ExtrasGo` doc, `gateslot/language.go` `goExtrasByKind` doc, and the gate extras row of `docs/languages.md`.
  - Covered: callers `gatecli/run.go` (both `runKeyLints` calls) and `roundgate.go` `commentLintExtensionsSource`.
  - Not wrong: the other "Go's extras" mentions (`gatecli/only.go`, `run.go:392`, `green.go:316`, `beamcli/dobbyprime.go`) do not list the extras.
- **`loomshed.NewVerifyGate` gains a `commentExtensions` parameter.**
  - Covered: the production caller `shedrecipe/entries_gate.go`.
  - Covered: test callers, the four loomshed integration tests and `webstercli/verify_parity_integration_test.go`.
  - Covered: its doc comment.
- **New field `shedrecipe.Env.CommentLintExtensions`.**
  - Covered: set in `loomcli/wiring.go` (`wireLightweight` and `wire`) and in envkit `FullEnv`.
  - Not needed: the other Env builders (`battencli/wire.go`, `loomrecipe/firstsession.go`, `landingdeps.go` `CodePerchGate`) build no verify gate.
- **`failuretrace.NewTracer` gains a `gateConfig` parameter.**
  - Covered: the production caller `loomcli/landingdeps.go`, which takes `geom.GateConfig` from `wireLanding`'s `c.runDeps.Geom`.
  - Covered: `trace_test.go` and the doc comment.
  - Not wrong: `failuretrace/locations.go:26` `ModulePath` doc ("empty when unknown").
- **`gatecli.tierFailedRun` gains a `language` parameter.**
  - Covered: callers in `copies.go` and `TestTierFailedRun`.
- **`modulePathOf` and both `readModulePath` copies are removed; `impactset.ModulePath` and `HubModulePath` are added.**
  - Covered: callers `budget.go`, `gomodule.go`, `tierrun.go` `runModules`, `weaverengine/verify.go` and `websterengine/verifygate.go`.
  - Covered: `impactset/doc.go`.
  - Covered: webster's `TestReadModulePath` cases move into `TestHubModulePath`.
  - No stale reference to the removed names is left; grep finds none outside `_lym`.
  - Not wrong: `runplan/verifyreport.go:90` speaks of `modulePath` generically.
- **`literalExemptions` edits.**
  - Covered: `pattern/PATTERN-language-table.md:47` and `docs/languages.md:100` both reword the Go tooling exemption to "runs only on lym's own repository".
  - Covered: `RequireNoStale` keeps the kept entries honest.
  - Not affected: `PATTERN.md`'s one-line entry, which does not name the exemption.
- **Ratchet entries in `cmd/lym/filelength_test.go`.** They are lowered with the shrunk files `tierrun.go` and `wiring.go`. Covered.
- **The `runlevel_git_test.go` scoper changes from `none` to `go`.** It is a fixture change forced by the row-gated card hint. Covered.
- **Commit messages.** No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer is present, and none is needed.
  - The removed `TestReadModulePath` assertions are still held by `TestHubModulePath`: the rows `AGoRowReadsTheModulePath` (same go.mod text) and `AGoRowWithNoGoModReadsNone`.
  - The commit bodies' claims match the diff.
- **Declared PATTERN changes.** The directive declares none, so there is nothing to check.

**Findings**

1. **LOW, consistency, `docs/overview.md:1477`.** Docs left stale by the row gating.
   - `docs/overview.md:1477-1479` describes `lint-comments` as reporting the comment-block breaks and long lines the working tree creates, with no mention that it reads nothing on a hub whose row takes no Go extras.
   - `internal/gatecli/doc.go:629-632` ("# Lint steps") says the same of the `comments` step.
   - The verb's Long help at `internal/loomcli/lintcomments.go:33-36` now states the gating, so the docs fall behind it.
   - Fix: add one clause to each, e.g. "on a hub whose language row takes Go's gate extras; on any other hub it reads no file".
   - Evidence: `docs/overview.md:1477`, `internal/gatecli/doc.go:630`.

Tool calls:
1. Grep for comment-lint descriptions that name Go files, to find docs outside the manifest.
2. Read `docs/overview.md` and `gatecli/doc.go` around the lint descriptions, plus the `loomshed/verifygate.go` doc, because the manifest held no docs that describe the lint.
3. Grep for lists of Go's extras and for stencils naming `lint-comments`, to find other places that describe the changed behaviour.
4. Grep the stencil and PATTERN lines that name `lint-comments`, to check their wording.
5. Grep for leftover references to `modulePathOf`, `readModulePath` and "lym's own Go tooling", and for go.mod mentions in trace and card-hint docs, to look for stale references.

I created no throwaway repositories.
