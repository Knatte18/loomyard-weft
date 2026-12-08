```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests, for the tests of the diff.

**The critical behaviours, and the test that pins each one**

- **Raddle-File skips `cost-runs` and `parts-over-bound` when filing.**
  - Why it is critical: an approved proposal, including one approved before this change, must still file. If it does not, the run is stranded at Raddle-File.
  - Pinned by `TestCheck/ApprovalChecksSkippedWhileFiling` (internal/raddleparser/check_test.go:127-134).
  - The row builds four parts with no `parts_reason` and a cost line that states no run count ("four arras parts"). It sets `b.Filing = true` and wants no findings.
  - If either check stopped honouring `Filing`, the row would fail.
  - Upstream, `TestCheckRaddleProposal/FilingFlagReachesTheBoard` (internal/loomshed/raddlecheck_test.go:145) pins that the filing flag reaches the board context.
- **`parts_reason` parses.**
  - Why it is critical: the parser refuses unknown keys. A wrong or missing JSON tag would make every proposal that carries the key unparsable, so it could not be approved or filed.
  - Pinned by `TestParse_OptionalKeys/PartsReason` (internal/raddleparser/proposal_test.go:81-85), a row in the existing table.
- **The singular form "1 run" counts as a run count.**
  - Why it matters: a one-part (tapestry) proposal would otherwise be refused at propose and approve.
  - It has no row of its own. The `internal/loomcli` verb tests still catch a break: `raddleTestProposal` builds "1 run: …" for a one-part proposal (internal/loomcli/raddleverbs_test.go:44). The success rows, such as `SuccessRecordsTheApprovalAndNamesLandedEntries` at line 309, would then meet `cost-runs`.

**Not critical, covered anyway as rows of the broad table**

- The `cost-runs` refusal: `TestCheck/ProposalCostLineMisstatesTheRunCount` (check_test.go:157).
- The `parts-over-bound` refusal: `TestCheck/PartsPastTheBound` (check_test.go:158).
- The `parts_reason` exemption: `TestCheck/PartsPastTheBoundWithAReasonPass` (check_test.go:159-162).

**Test-economy checks**

- All three new `TestCheck` rows and the new `TestParse_OptionalKeys` row sit in existing table-driven tests. The diff adds no new test function and nothing redundant: no other row pins either new check or the reason exemption.
- No row is tautological. `addParts` sets an input cost line from the part count; the expected findings are literal check names.
- The fixture cost lines match the fixture parts:
  - "2 runs of two arras parts" matches the two arras parts of `validProposal` (fixture_test.go:61) and of `validRaddleProposal` (raddlecheck_test.go:67).
  - "3 runs" in `SlugFiledTwice` (check_test.go:117) matches its three parts.
- No check was loosened. The renamed row (formerly `EdgeChecksSkippedWhileFiling`) keeps its edge and cost-line-sum mutations, still sets `Filing`, and still wants nil. It only adds the two new checks' triggers.
- The new refusals' detail text has no row in `TestCheck_DetailNamesTheWayForward`. That is a missing single-refusal test, which is not a finding under PATTERN-refusal-way-forward.

**Findings**

None.

Throwaway repositories created: none.

**Tool calls**

1. I read internal/raddleparser/check_test.go lines 125-140. My context showed only the diff hunk of `ApprovalChecksSkippedWhileFiling`, and I needed to confirm the row still sets `b.Filing = true`.
