```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I traced each change in the diff to a decision in the amended board entry.

**Decisions**
- G1 (Goal, Idea): a lym test compares lym's agent grants with tenter's `cli/testdata/lym-agent/grants.yaml` at the tenter version in `go.mod`, and fails on any difference.
- A1 (Added after Discussion, parent, 2026-12-11): ship the lym-agent policy in the repo beside `internal/tenting`, as the template an operator puts in `_tenter/`.
  The test compares it semantically (parsed with `tenter.ParsePolicy`, comments ignored) with tenter's testdata at the `go.mod` version, read from the module cache.
  Nothing writes `_tenter/`.

**Changes, and what each traces to**
- C1, new file `internal/tenting/agentpolicy/grants.yaml`: the shipped template. Traces to A1.
  Its header says the operator copies it into `_tenter/` and that no lym program writes there, which matches A1's no-writer rule.
  Once comments are stripped, its body equals tenter's testdata at the required version (the handler's `diff` returned 0).
- C2, new file `internal/tenting/agentpolicy_test.go`: the comparison test. Traces to G1 as A1 amends it.
  It parses both files with `tenter.ParsePolicy` (`agentpolicy_test.go:80-88`).
  It finds the tenter module directory with `go list -m`, so it reads whatever version the build requires, which is the module-cache copy of the `go.mod` version when no replace directive applies (`agentpolicy_test.go:57-76`).
  It fails on a difference in any section (`agentpolicy_test.go:38-53`).
- C3, the `internal/tenting/tenting.go` package-doc paragraph: forced by C1 and C2, because the package doc names what the directory holds.
  The diff makes no change to production code, so no writer of `_tenter/` is added. That agrees with A1.
- C4, the two added lines in `docs/overview.md`: forced by C1 and C2, because the overview's paragraph on `_tenter/` now names the shipped policy and its test.

**Decisions, and what builds each**
- G1: C2, with C1 as the file it compares.
- A1: C1 (template, no writer), C2 (semantic comparison through `ParsePolicy`, read from the module cache at the required version), and C3 and C4 as the docs these force.

**Findings**
None. Every change traces to a decision or is forced by one, and every decision has a change that builds it. No commit carries a `Pattern-Departure:` trailer, and none is needed.

Outside my lens, in one sentence: the test lists the six `tenter.Policy` fields by hand (`agentpolicy_test.go:38-46`), so a field tenter adds later would go uncompared; that is for the correctness lens.

Tool calls: none. Throwaway repositories created: none.
