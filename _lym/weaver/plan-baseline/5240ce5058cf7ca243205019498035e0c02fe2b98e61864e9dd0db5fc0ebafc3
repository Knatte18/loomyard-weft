# Card 22 — shed-cut

**Custom:**
- `internal/battenshed/approvalacted_test.go`
- `internal/battenshed/classify_test.go`
- `internal/battenshed/config_test.go`
- `internal/battenshed/create_test.go`
- `internal/battenshed/ctx_test.go`
- `internal/battenshed/handbacknotice_test.go`
- `internal/battenshed/innerrun_awaiting_test.go`
- `internal/battenshed/innerrun_failures_test.go`
- `internal/battenshed/innerrun_halted_test.go`
- `internal/battenshed/innerrun_memory_test.go`
- `internal/battenshed/innerrun_owner_test.go`
- `internal/battenshed/innerrun_parentlock_test.go`
- `internal/battenshed/innerrun_respawncap_test.go`
- `internal/battenshed/innerrun_test.go`
- `internal/battenshed/innerrun_wait_test.go`
- `internal/battenshed/land_test.go`
- `internal/battenshed/landfriction_test.go`
- `internal/battenshed/notice_test.go`
- `internal/battenshed/rig_test.go`
- `internal/battenshed/rownotice_test.go`
- `internal/battenshed/seam_enforcement_test.go`
- `internal/battenshed/seamchild_test.go`
- `internal/battenshed/stophold_test.go`
- `internal/battenshed/stuck_test.go`
- `internal/battenshed/teardown_test.go`

**After:**
- `18-shed-innerrun-rules`
- `19-shed-producer-rules`
- `20-shed-rig`
- `21-shed-flows`

**Intent:**
Delete `internal/battenshed`'s narrow tests that a row of cards 18 and 19 or a flow of card 21 covers, working from the redundancy report, per the decision record's added entry: one card for the package, never one per test.

1. Run `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./internal/battenshed -out .scratch/test-redundancy-test-cut-dobby-batten.md`, the command the decision record's added entry names, with `tier2` added to the tags only if the package holds a `tier2` test.
   The report file is not committed.
   Its evidence is the stderr line `redundancy: <pkg> (<n> tests)` and the package section's candidate list, which the commit message names.
2. Delete each top-level test the report lists as removable whose rule a kept row or flow holds, and name in the commit message, per deleted test, the row, flow or lower-package test that covers it, or the D6 clause that lets it go.
   A test the report lists under no coverage stays unless a D6 clause other than the first lets it go;
   a past case that guards something critical stays as a row or a flow step.
   The report judges top-level tests only, so no subtest is deleted on its word alone.
3. Delete each harness, fake or fixture no test uses after the deletions (D8), fold the per-file harness types still used into options of one harness in `rig_test.go` so no other file declares a harness or fake type (D2), and delete a test file the cut empties.
4. Keep a `//testtiming:keep` marker only on a surviving test whose reason still holds (D6).
5. Run the same command again; its report is the proof that no deleted test was the only holder of a rule.

`TestToldGeometryInvariant_AllowlistOnly` in `seam_enforcement_test.go` keeps its assertions and is never deleted (D7); the file is listed so its other tests, if any, are judged by D6.
`testmain_test.go` and `seamchild_linux_test.go` are not in this card's list, and the `tier1` child-process test stays (D4).
After this card, the session runs one `tier1` gate call naming `./internal/battenshed` and no test filter, so the package's `tier1` row in `lym gate report --slug test-cut-dobby-batten` covers every test for D10.
A kept test that reaches a refusal asserts its message, way forward included (`PATTERN-refusal-way-forward`).
No background file under `pattern/` cites a test of this package, so none changes.
A `grep -rn` for each deleted test name over `pattern/` and over the package's `.go` files proves that:
each hit outside the deleted test's own doc comment is pointed at the row or flow that now holds the rule.

The card is `Custom` because the tests it deletes are the ones the report names when it runs; the list above is every test file of the package the report can name.
The cut only removes tests and helpers, so it shortens the package's `tier0` run.
