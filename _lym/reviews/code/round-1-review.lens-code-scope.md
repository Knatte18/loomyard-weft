```yaml
lens: code-scope
outcome: reported
```

Lens code-scope: tracing each change in the diff to the goal points of the decision record's board entry.

**Decisions.** The record has no `Added after Discussion` entries, so the goal points come only from `## Goal`, under `## Fix`:
- **G1:** count a `git tag` call with no writing option and no operand as list-only.
- **G2:** add a `cluster_test.go` case for it.

**Changes, each traced to a decision:**
- **C1** (`internal/burlerengine/cluster.go:680-701`) traces to G1. The diff adds a `hasOperand` flag, sets it on a word that does not start with `-`, and returns `listMode || !hasOperand`. The early return for no words is gone because the final return now covers that case.
- **C2** (`internal/burlerengine/cluster.go:687`) traces to G1. On `--` the code now returns `listMode || !hasOperand && i == len(args)-1`, so `git tag --` with nothing after it counts as a list, and an operand after `--` still counts as one. A call that names no tag is what G1 asks to pass, so this branch belongs to G1, not to new scope.
- **C3** (`internal/burlerengine/cluster.go:674-679`) is forced by C1. The doc comment of `gitTagListsOnly` is rewritten for the widened rule; the old text would be stale.
- **C4** (`internal/burlerengine/doc.go:279-280`) is forced by C1. The package doc's sentence "Bare or list-mode `git tag`" would be stale, so it is replaced with the no-writing-option, no-operand rule.
- **C5** (`internal/burlerengine/cluster_test.go:525-530`) traces to G2. It adds three rows that must not count as mutating: `--sort=-v:refname` (the reported case), `--sort -v:refname` and `--format=...`.
- **C6** (`internal/burlerengine/cluster_test.go:464-465`) is forced by C1 and C2. It adds two rows that must still count as mutating: `--sort=... v1` and `-- v1`. They pin where the widened rule stops.

**Decisions, each with the changes that build it:**
- **G1** is built by C1 and C2, with C3 and C4 forced by them.
- **G2** is built by C5, with C6 forced by C1 and C2.

**Findings:** none. Every change traces to G1 or G2 or is an edit a traced change forces, and both goal points are built. The single commit `94fdd9d36` has no `Pattern-Departure:` trailer, and none is needed.

**Tool calls:** none. My inherited context already held the decision record, the diff pieces, the commit log and the definitions I needed.

**Throwaway repositories:** none created.
