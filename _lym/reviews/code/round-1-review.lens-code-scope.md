```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points in the decision record.

**Decisions.** The record is a decision record alone with no `Added after Discussion` entries, so the decisions are the four goal points of the board entry:
- **G1:** `CheckExportName` built an empty plan, whose absent language is `go`, so the parts check judges a `.go` unit on every hub.
- **G2:** `unitDir` / `CardTargetDirs` set `NamesGo` from a `.go` extension under every plan language.
- **G3:** `classifyAmbiguity` read `.go` files for its callers before any plan-kind check.
- **G4:** `HoldsTierTest` and `TestsUseLymBinary` were reached from `gatecli` `tierrun.go` and `farmattempt.go` by a config choice, not by the go-packages kind.

**Per change:**
- **C1, gate tier test reads (G4).** Adds `readsTierTests` to `scopekind.go`, sets `run.go:122`, adds the `tierTestsUnread` field in `cli.go`, gates `{test_targets}` in `tierrun.go:772` and `farmattempt.go:261`, and changes `needsPrebuiltLym` to take the request. `doc.go` is updated.
  - The `copies.go:66` and `farmattempt.go:287` call sites are forced by the signature change.
  - `soleCachedTier`'s `HoldsTierTest` read is reached only through `narrowedSteps`, so the same gate covers it.
  - Tests: `testtargets_test.go` and the `tierrun_test.go` subtest. Commit 3b036a2's `test_integration_test.go` edit is forced, since the old test now needs the Go row to keep its behaviour.
- **C2, card target directories (G2).** `targetDir` and `unitDir` in `targetdirs.go`, plus the `TargetDir.NamesGo` doc line and the test in `targetdirs_test.go`.
- **C3, parts export language (G1).** Changes `CheckExportName(language, handle)` in `exportname.go` and its tests.
  - Forced, to carry the language to the one caller: `partsparser.Check`, `checkExports`, `Validate` and `doc.go`; `loomshed.NewPartsGate` and its tests; `shedrecipe.Env.HubLanguage` and `entries_gate.go:262`; `loomcli/wiring.go` (the hub language feeding Env) and `loomcli/validate.go` (the `validate-parts` verb's own call of `Validate`).
  - The new `check_test.go` rows test G1 directly.
- **C4, build-constraint classification (G3).** The `goSource` flag on `classifyAmbiguity`, with callers in `create.go`, `handle.go`, `donecheck.go`, `resolve.go` (`resolveVerdict`) and `plangate.go` (`partitionedAnswers`).
  - Forced: `deleteorder.go:203`, which calls `partitionedAnswers`, and `index.go:187` `ResolveGlyphs`, which calls `resolveVerdict` and has no plan. The new `candidatesGoSource` and `planparser.GoToolchainAlphabet` (`glyphref.go:130`) serve that plan-less caller by reading the candidates' alphabets through the table's rows, which G3's "read its language through the … row" allows.
  - `doc.go` and the tests in `buildenv_test.go` and `planlanguage_test.go` go with it.

**Per decision:**
- G1 is built by C3.
- G2 is built by C2.
- G3 is built by C4.
- G4 is built by C1.

Every hunk traces to a goal point or is forced by a traced change, and every goal point has a change that builds it.

`internal/loomcli/hardenwiring.go:343` still wires `impactset.HoldsTierTest` into the harden campaign. G4 names only the two `gatecli` sites, so that wiring is outside the entry's scope and is no finding under this lens.

Findings: none.

Tool calls: none; my inherited context held everything the procedure needed. I created no throwaway repository.
