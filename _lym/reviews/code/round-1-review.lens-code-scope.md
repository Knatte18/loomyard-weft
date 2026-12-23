```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the goal points of the decision record. The record has no `Added after Discussion` entries and no rulings.

**Goal points and the changes that build them**
- G1a, report each help text over its byte cap, in seconds and with no test run: `internal/helplint` (C1) and the help part of `lintlimits.go` (C2). Built in part, see finding 1.
- G1b, report each package that declares more tests than its budget allows: `TestCountRises` (C3) and the rises part of `lintlimits.go` (C2). Built.
- G1c, a check beside `lym loom lint-comments`: C2, with its registration and wiring in `cli.go` and `arm.go`. Built.
- G2, read the help texts from the working tree's source: C1. Built.
- G3, share the cap and the count with the gate: the cap through the `//lym:help-cap` marker and the assertion in `TestCLIForm_EveryCommand` (C4), the count through `readTestCounts` and `countRise` (C3). Built.
- G4, name the check in item 6 of the darn fragment: C5. Built, where it names `lint-comments`.
- G5, a repository lacking a cap or a test budget passes, and nothing is said of it:
  - `Lint` returns an empty report when no cap is marked.
  - `TestCountRises` returns none with no gate config, no Go extras, no Go module or no parent branch.
  - The envelope adds no field in these cases. Built.
- G6, run-measured budgets stay with the gate: no change touches them. Held.

**Changes and what they trace to**
- C1, `internal/helplint` with its tests and `testmain_test.go`: G1a, G2, G3, G5.
- C2, `internal/loomcli/lintlimits.go`, `cli.go`, `arm.go`: G1a, G1b, G1c. The `partly_read` field is part of G1a, since it names where the reading falls short. Running from the records sibling matches `lint-comments`, so it traces to "beside `lint-comments`".
- C3, `internal/gatecli/testcounts.go`, and `errNoGoModule` in `gomodule.go`: G1b, G3, G5. Turning the `execution` methods into functions is forced by the sharing.
- C4, the cap marker and assertion in `cmd/lym/clitree_test.go`: G3.
- C5, `darn-fragment-docs-and-commits.md`: G4.
- C6, `TestCountRiseText` split out in `internal/gateslot/budgetrecord.go`: forced by C2, which has no run label to print. The rendered gate line keeps its text.
- C7, added cases in `budget_integration_test.go`, `lintfamily_integration_test.go`, `wiring_test.go`, `wiringfamily_pairhub_test.go`: forced by C2 and C3.
- C8, `docs/overview.md`, `internal/loomcli/doc.go`, `internal/gatecli/budgetdoc.go`, `PATTERN-cli-cobra.md`, `PATTERN-gate-slot.md`, `PATTERN-test-speed.md`: forced, since each lists or describes what C2 to C4 change.
- C9, the retro index entry and the report preamble: forced by `PATTERN-research-preamble`, since the change acts on proposal 3.

No change traces to none, and no goal point is left without a change.

**Findings**

1. LOW, `scope`, `contracts/stencils/darn/darn-fragment-docs-and-commits.md:16`
   - Summary: item 6 promises that the check finds "each help text over its byte cap", but it does not judge the texts it can only partly read, and item 6 never mentions `partly_read`. A writer who lengthens such a text gets `ok: true` and can still fail `TestCLIForm_EveryCommand`, which is the cost G1a is meant to remove.
   - Evidence:
     - `internal/helplint/lint.go`, `Lint`: a text within the cap that is not `whole` goes to `Unread`, not `Findings`.
     - `internal/loomcli/lintlimits.go`: `partly_read` is set on a passing envelope and never fails it.
     - The verb's run on this tree lists nine such texts, among them `internal/configcli/configcli.go:713` and `internal/gatecli/redfirst.go:93`.
   - Fix: have item 6 say that a text listed under `partly_read` is measured only in part, so a writer who changed one keeps it well under the cap.

**Tool calls:** none. No throwaway repository was created.
