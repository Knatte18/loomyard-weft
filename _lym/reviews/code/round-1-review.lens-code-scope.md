```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I mapped each change in the diff `92a35f33a..HEAD` to the `## Goal` points of the decision record. The record has no `Added after Discussion` entries.

**Decisions (the Goal points):**
- **G1:** for each "lym's own Go tooling" exemption, find where its code runs.
- **G2:** an exemption whose code runs on any hub reads its language from the row, and the exemption goes.
- **G3:** an exemption whose code runs only on lym's own repository stays, with a `Why` that says where it runs.
- **G4:** check the rest of `tierrun.go` for a go.mod read outside `modulePathOf`.
- **G5:** each go-kind exemption is reached only when its kind is chosen, so a python or C# hub never reaches it.
- **G6:** the change description reports which exemptions stay and why.

**Per change:**
- **C1** (`impactset.ModulePath` and `HubModulePath`, `modulepath_test.go`, the four duplicate readers merged into one): traces to G2.
- **C2** (`failuretrace.NewTracer` takes the gate config and reads go.mod through the row; the `landingdeps.go` caller; `trace_test.go`): traces to G2. The caller and the test are forced by it.
- **C3** (`weaverengine` `cardHint` reads through `HubModulePath`): traces to G2.
- **C4** (`websterengine` `modulePath` seam reads through `HubModulePath`; `readModulePath` and `TestReadModulePath` removed; `runlevel_git_test` scoper changed from none to go): traces to G2. The test edits are forced by it.
- **C5** (`gatecli.tierFailedRun` reads through the row; `copies.go` callers; `TestTierFailedRun` dotnet row): traces to G2.
- **C6** (`modulePathOf` removed; `runModules`, `narrowToPackages` and `goModuleOf` call `impactset.ModulePath`; ratchet entry for `tierrun.go` lowered): traces to G2 and G4.
- **C7** (`commentlint` takes extensions; `gateslot.Config.CommentLintExtensions`; `runLints`, `runKeyLints` and `run.go`; `loomshed.NewVerifyGate` parameter; `shedrecipe.Env` field; `entries_gate.go`; `commentLintExtensionsSource` and its wiring; `lint-comments` verb; `envkit`; the loomshed and webstercli test call sites): traces to G2, because the comment lint runs in every hub's verify gate. The callers and tests are forced by it.
- **C8** (`ExtrasGo` and `goExtrasByKind` comments; the gate extras row in `docs/languages.md`): forced by C7, since the comment lint joins the `go` extras kind.
- **C9** (`gateTierTags` moved from `wiring.go` to `roundgate.go`; ratchet entry for `wiring.go` lowered): forced by C7. The new field would grow the ratcheted `wiring.go`, and PATTERN-file-length forbids that.
- **C10** (`literalExemptions`: five entries removed, `testcover` `Why` rewritten, `impactset` `Why` widened): traces to G2 and G3.
- **C11** (`PATTERN-language-table.md` and `docs/languages.md` exemption wording): forced by C10 and G3.
- **Change description**, "Which exemptions stay and why" table: traces to G6.

**Per decision:**
- **G1:** C10 and the change description table.
- **G2:** C1 to C7 and C10.
- **G3:** C10 (`testcover` `Why`) and C11.
- **G4:** C6. This one is only partly built; see finding 2.
- **G5:** no change builds it. The change description defers it; see finding 1.
- **G6:** the change description.

No change traces to nothing, so there is no unrequested scope.

**Findings:**

1. **MEDIUM, scope.**
   - **Location:** the change description, "Go-kind exemptions reached outside their kind"; the code is in `internal/planparser/exportname.go`, `internal/planparser/targetdirs.go`, `internal/planglyph/buildenv.go` and `internal/impactset/`.
   - **Summary:** G5 asks that a python or C# hub never reach a go-kind exemption. The diff finds four sites that a hub reaches without the go kind chosen, keeps all four as they are, and defers them to a follow-up note. No change builds G5's outcome, and the change description does not present the deferral as a parent correction.
   - **Evidence:** `summary.md`, the four bullets ending "They are recorded as follow-up note `go-kind-literal-reach`". `internal/partsparser/check.go:200` calls `planparser.CheckExportName` with no kind check. `internal/batcher/dag.go:186` and `internal/batcher/estimate.go:368` call `planparser.CardTargetDirs`, which reaches `unitDir` at `targetdirs.go:402`. The goal text is in `decision-record.md:24-25`.
   - **Fix:** gate each of the four sites on the row's kind. If the task ends at "check", the parent rules the deferral instead.

2. **LOW, scope.**
   - **Location:** `internal/gatecli/tierrun.go:959-967` (`runModules`) and `internal/gatecli/budget.go:338`; the exemption text is at `internal/langtable/literalscan_enforcement_test.go:44`.
   - **Summary:** G4's check leaves go.mod reads in `tierrun.go`. `runModules` and `narrowToPackages` call the ungated `impactset.ModulePath`, so a go-json tier counter decides whether go.mod is read, not the hub's row. A tier's counter is not tied to its row: `gateslot/tiers.go:314` accepts any counter under any scoper. The `impactset/` exemption's new `Why` says "the go.mod read it gates on that kind", which these call sites do not do.
   - **Evidence:** `tierrun.go:448` and `:918`, where `emptyTierFailure` runs only when `TestsRun` is non-empty, which holds for go-json only (`counters.go:319` against `pytestcounter.go:116`). `budget.go:219` and `:331-338`. `gateslot/tiers.go:314-320`.
   - **Fix:** route these reads through the row, as `HubModulePath` does. Otherwise make the `impactset` `Why` say that `ModulePath` is also read under a go-json counter.

Tool calls:
1. Grepped the callers of `CheckExportName`, `CardTargetDirs` and `unitDir`, and the counter checks in `gateslot`. The manifest held neither the reach of the four go-kind sites G5 asks about nor whether a tier's counter is tied to its row.

No throwaway repository was created.
