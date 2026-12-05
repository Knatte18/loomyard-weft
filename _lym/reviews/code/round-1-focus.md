---
round: 1
focus:
  - "internal/areacli/init.go and geometry.go: the refactor that splits ruleset gathering from the start's marketplace check.
    Does `area init` keep its refusal and behave as before, and does measure.go reach the same ruleset init would apply?"
  - "tools/machinecost/landlock.go and main.go: the restriction is applied to the tool's own process before the first measurement.
    Does every timed start, file operation and git step inherit it, and are failure paths (unsupported ABI, apply error) reported and not silently run unrestricted?"
  - "docs/research/platform/landlock-cost-2026-12.md: every quoted figure, claim of cost, and agreement or improvement against its measured case.
    Does it state machine, kernel and Landlock ABI, link docs/benchmarks/gate-test-xdr.md, and stay within the record's 2 modes x 3 repeats cap?"
  - "docs/research/README.md and the report: research index preamble and location per the decision record's added entry (docs/research, not docs/benchmarks),
    and no tooling names (board, Sketch, decision record, lym tasks) in repository docs the diff adds."
  - "tools/machinecost/cli_test.go: changed assertions that exist at the review base. Were any widened or removed without a Loosened-Check trailer?
    Do new tests follow the test economy rule?"
  - "Docs the repository's constraints name for this kind of change (internal/areacli/doc.go, machinecost docs/help text): do they land in the same diff?"
---

Focus set from the decision record's goal (a `--landlock` mode for `tools/machinecost`, report recorded under docs/research)
and the diff's file list.
