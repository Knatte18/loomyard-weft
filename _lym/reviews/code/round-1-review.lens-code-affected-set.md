```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change, I listed what reads or describes it and checked whether the diff leaves any of it wrong.

**Affected set per change**

- **`gitTagListsOnly` behaviour (`internal/burlerengine/cluster.go:674-701`)**
  - Only caller is `gitInvocationMutates` at `cluster.go:332`, which needs no change. Covered.
  - Tests are `TestFirstMutatingGitCommand` (`cluster_test.go:412`), which gained rows for `--sort` in both value forms, `--format` with no operand, a tag name beside `--sort`, and `git tag -- v1`. Covered.
  - `mutatingGitCommands` doc comment (`cluster.go:144-145`, "A git tag counts only when it does not merely list tags") is still true. Covered.
  - The function's own doc comment (`cluster.go:674-679`) states the new rule, including the cluster exception. Covered.
  - The `doc.go:279` package paragraph was rewritten but says more than the code does. See F1.
  - No fork-facing stencil mentions what `git tag` forms pass. `contracts/stencils/burler/burler-cluster-fan.md` and `burler-fix-self-check.md` carry the fork git rules but say nothing on tag listing. `docs/overview.md` has no tag audit wording. Covered, nothing forced.
- **PATTERN rules**
  - No declared PATTERN changes in the directive, so none need to land.
  - `PATTERN-file-length`: `cluster.go` is 910 lines, under the cap of 1000.
  - `PATTERN-test-speed`: rows were added to the existing table test, with no new top-level test.
  - Covered.
- **Commit message**
  - The `Root-Cause:` trailer names the defect the diff removes, in `gitTagListsOnly`.
  - There is no `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed, since no existing row was loosened or removed.
  - Covered.
- **Change description (`_lym/landing/summary.md`)**
  - Its claims about the test rows and about `git tag -- v1` match the diff. Covered.

**Findings**

- **F1**
  - Severity: LOW
  - Class: consistency
  - Location: `internal/burlerengine/doc.go:279`
  - Summary: The package doc says a `git tag` "with no tag-writing option that names no tag or runs in list mode passes". The code still counts any unparsed short-option cluster as mutating, so `git tag -ln` and `git tag -ln5` fail even though they name no tag and run in list mode. The function doc (`cluster.go:679`) states that exception; the package paragraph omits it, so it describes a wider pass than the code gives. Fix: add the short-cluster exception to the `doc.go` sentence, or reword it so it does not promise that every no-operand form passes.
  - Evidence: `doc.go:279`, `cluster.go:694-695`, `cluster.go:679`.

**Tool calls**

1. Grep of md, tmpl and yaml files for `git tag`, list-mode and git-mutating wording, plus repo-wide `gitTagListsOnly` references. My context had only `internal/burlerengine`, not docs or stencils.
2. Grep of `docs/overview.md` and the stencil directories for the tag audit wording. This checked whether the first grep's hit was relevant.
3. Grep for the source of the fork git-rules boilerplate (`contracts/stencils/burler/*`) and any tag wording in it. I needed to rule out fork-facing wording the diff would make stale.

I created no throwaway repositories.
