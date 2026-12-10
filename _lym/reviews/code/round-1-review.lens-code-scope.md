```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to a point of the board entry's `## Goal`. The decision record has no `Added after Discussion` entries.

**Goal points (board entry `## Goal`, Delivers/Takes/Exports)**
- G1. One broad test per family or hub shape, split only for D1's 6 s bound, each over one hub copy where its steps share one. Every step is kept except those ts-loomcli-parent-push cut (Takes, "Of D6").
- G2. The serial tests D6 keeps apart: each at most 1 s alone, summing at most 6 s.
- G3. Every tier1 and tier2 hub is a copy of a registered template, with stencils from the per-binary cache (D7).
- G4. A tier0 test caps the package's hubforge/gitkit call sites at the count the change leaves, modelled on `internal/fabricengine/builderbudget_test.go` (D8).
- G5. The four tier2 tests under D2's step rule (D9).
- G6. D1's package figures, the serial times and their sum, and the git process count before and after.
- G7. D10's preamble and index update.
- G8 (Exports). No production symbol; the cap and counter are test-only.

**Changes → goal point**
- The family fold (the wiringfamily, recordsfamily, readsfamily and historyfamily files, plus pusherfamily, lintfamily, the aheadawait/parkedrun rewrite and the deleted per-seam files) → G1.
- The serial merges (`recordsfamily_serial_test.go`, `wiringfamily_serial_test.go`, `prepush_skip` registration) → G2.
- The new registrations (await, history-pawl, pusher, reads, records-beam, wiring-beam, treescope, `verbsStubProviderRegistration`) and the `seedStencilCopies` swaps in `landlocally`, `integration_driverbootstrap` and `wiringfamily_autonomy` → G3.
- `internal/loomcli/builderbudget_test.go` → G4. The move into `internal/testkit/scankit/buildercalls.go` and the `fabricengine` rewrite are forced by G4: the Goal names the fabricengine test as the model, so a second caller extracts the shared counter. The record's Scope section is not the measuring stick. The counter sits in a testkit package, so G8 holds.
- `integration_driverbootstrap_test.go` and `smoke_driverstrand_test.go` registrations → G3/G5.
- `export_test.go` drops `PairHubShape`: forced, since the owner-verdict test moved into package `loomcli`.
- The `landDependency` landings counter in `parkedrun_integration_test.go`: forced by G1's shared hub.
- `docs/research/README.md` and the report preamble → G6, G7.
- The renamed `t.Run` names in `smoke_test.go` and `smoke_prebootstrap_integration_test.go`, and the reworded "Tier 1"/"tmux-tier" comments in `smoke_driverstrand_test.go` and `smoke_helpers_test.go` → traced to no goal point.
- The dropped CRLF lint step → contradicts G1's "every step kept".

**Goal points → changes**
- G1: the fold, but one step was dropped (finding 1).
- G2: the serial merges.
- G3: the registrations and the cache swaps.
- G4: the builder cap and the scankit move.
- G5: fixture-only changes. No step of the four tier2 tests was moved or cut, and nothing in the diff shows a step that D2 would move. No finding.
- G6 and G7: the docs.
- G8: holds.

**Findings**

1. **MEDIUM | scope** | `internal/loomcli/lintfamily_integration_test.go`
   - **Summary:** The fold drops the lint step "an untouched overview with CRLF line endings succeeds". The Goal keeps every step except those ts-loomcli-parent-push cut, and D6 lets the fold cut only hub steps whose rules move to `internal/loomcore`. This step is not a hub step, and its rule sits in `internal/pattern`, not `internal/loomcore`.
   - **Evidence:** the deleted `lintcomments_integration_test.go` (diff part 4, lines 106-111); the summary's `## Steps dropped`; the decision record's `## Goal` Takes clause "every step kept but those ts-loomcli-parent-push cut".
   - **Fix:** restore the step as a substep of `lintStepCommentsAndOverview`, after `ACleanTreeSucceeds`.

2. **LOW | scope** | `internal/loomcli/smoke_test.go:123-133`, `internal/loomcli/smoke_prebootstrap_integration_test.go` (subtest names), `internal/loomcli/smoke_driverstrand_test.go:1-4,170`, `internal/loomcli/smoke_helpers_test.go:1-4,270`
   - **Summary:** Subtest renames to CamelCase and comment rewording in tier2 and prebootstrap tests trace to no goal point. They are not forced by a traced change, and no `Pattern-Departure:` trailer explains them.
   - **Evidence:** diff part 13, lines 9-117; diff part 13, lines 139-207; diff part 12, lines 645-701 and 733-786.

Tool calls: none. I created no throwaway repositories.
