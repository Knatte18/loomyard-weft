---
verdict: APPROVED
findings:
  - id: F1
    carries: F4
    severity: MEDIUM
    class: design
    location: internal/loomcli/validateparts_test.go#TestValidatePartsCmd
    summary: the new validate-parts rows set c.env.HubLanguage by hand, so no test fails if wire in internal/loomcli/wiring.go stops copying gate.yaml's row name into Env.HubLanguage, or if resolvePlainGateClosure in internal/shedrecipe/entries_gate.go or NewPartsGate in internal/loomshed/partcheck.go stops passing it on
    fix: "Pin both live paths of the hub language with a non-go scoper and a Go file unit. (1) Wire path: in a loomcli test that already drives c.wire over a hub, such as TestGoDriverDeps_CarryTheConfiguredNetworkWait in internal/loomcli/notifystamp_integration_test.go (tier 1), write the hub's gate.yaml with writeHubGateConfig(t, <hub path>, strings.Replace(gateConfigWithTwoTiers(), \"scoper: none\", \"scoper: python\", 1)) before wire, then assert c.env.HubLanguage == \"python\" after it. Unverified: that this test's hub fixture exposes the hub path writeHubGateConfig takes, and that a python scoper loads with gateConfigWithTwoTiers' tiers; the helpers exist (internal/loomcli/hubfixture_helper_test.go:148, internal/loomcli/landingdeps_verify_test.go:29) and the shipped table holds a python row, but the fixture body was not read. If it does not, put the assertion in another wire-driven loomcli test whose hub gate.yaml can be written. (2) Parts gate path: in TestNewPartsGate in internal/loomshed/partcheck_test.go, add a case writing splitPartsFile(\"plan:internal/x#NewThing\", \"plan:internal/x/x.go#Thing\") and calling NewPartsGate(anchorPath, t.TempDir(), recordPath, 6, \"python\")(), expecting a pass; and in internal/shedrecipe/entries_parts_test.go set env.HubLanguage to \"python\" in a case that runs the parts gate closure partsWriteEntry builds over such a parts file, expecting a pass. Unverified: whether partsWriteTestEnv's seat fake runs the gate closure; if none of its cases runs it, the TestNewPartsGate case alone covers the loomshed hop and the shedrecipe hop stays uncovered."
prior:
  - id: F1
    status: resolved
    answer: internal/gatecli/tierrun.go holds 1089 lines, its ratchet entry; TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet passes.
  - id: F2
    status: resolved
    answer: internal/loomcli/wiring.go holds 1668 lines, its ratchet entry; the ratchet test passes.
  - id: F3
    status: resolved
    answer: The handle-malformed row now carries the requested text, and it matches CheckExportName.
  - id: F4
    status: open
    answer: The landed rows set c.env.HubLanguage directly and never load a gate.yaml, so the wire and parts-gate hops stay unpinned; carried as F1.
  - id: F5
    status: resolved
    answer: validate-parts passes c.env.HubLanguage and loads gate.yaml no second time.
  - id: F6
    status: resolved
    answer: The go-language row is gone from TestCheck and the python row stays.
---

### [MEDIUM] The hub language's live path from gate.yaml to the parts check is still unpinned

**Location:** `internal/loomcli/validateparts_test.go#TestValidatePartsCmd`, with the unpinned hops at `internal/loomcli/wiring.go:1000`, `internal/shedrecipe/entries_gate.go:262` and `internal/loomshed/partcheck.go#NewPartsGate`.

**Issue:** `partsFixture` builds a `loomCLI` with a hand-made `shedrecipe.Env` and never runs `wire`, so the two new rows only pin that `validate.go` reads `c.env.HubLanguage`.
Delete `HubLanguage: gateCfg.Language().Name` from `wire` and every test still passes, yet a python or dotnet hub's validate-parts and Parts-Write gate fall back to the absent language `go` and refuse a `.go` file unit again, which is the bug this task fixes.
The same holds for the shedrecipe hop: every `NewPartsGate` call in `internal/loomshed/partcheck_test.go` passes `""`, and no shedrecipe test sets `Env.HubLanguage`.
`grep -rn HubLanguage --include=*.go` finds no test reference outside `validateparts_test.go`.
The round-1 fix asked for a hub gate.yaml with a python scoper, or failing that a case where the verb or the parts gate runs over such a hub; neither landed.

## Focus verdicts

- File-length ratchet: `lym gate test ./cmd/lym -- -run TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` passes; `tierrun.go` holds 1089 lines and `wiring.go` 1668, each equal to its entry.
- Hub language path: the code carries the language correctly. `gateslot.LoadConfig` returns the zero `Config` with `ErrConfigAbsent`, whose `Language()` looks up an empty table and yields an empty `Name`, so a hub without gate.yaml keeps the absent language. `entries_gate.go` passes `env.HubLanguage` to `NewPartsGate`, and `validate.go` passes `c.env.HubLanguage` to `partsparser.Validate`. The test question is answered no, as F1 records.
- Spec row: the `handle-malformed` row matches `CheckExportName`. A handle with no `#` is refused under every language; a `.go` unit is refused only when `Plan{Language: language}.GoToolchain()` holds; `PlanRow` maps an empty language to the absent plan language and matches a row by name or glyph alphabet, so `dotnet`, `python` and `none` hub rows pass a Go file unit and an empty hub language refuses it.

The packages the diff touches pass at tier0 (`lym gate test` over partsparser, planparser, planglyph, loomshed, loomcli, shedrecipe and gatecli).
