---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/burlerengine/cluster.go#gitTagListsOnly
    summary: An option-only git tag whose word the shell may split, such as git tag --sort=$X, git tag --$X or git tag --format $(cmd), now passes the audit, though the split can add an operand that creates or deletes a tag; before the diff such a call counted as mutating.
    fix: "Give gitTagListsOnly the invocation's splitting set (change its signature to gitTagListsOnly(args []string, splitting splittingWords) and pass invocation.splitting at internal/burlerengine/cluster.go:332). Outside list mode, return false when any word of args, an option value skipped through gitTagValuedListOptions included, is in splitting: so the final return becomes listMode || !hasOperand && !slices.ContainsFunc(args, splitting.includes), and the -- branch applies the same check to the words before it. Add rows to TestFirstMutatingGitCommand in internal/burlerengine/cluster_test.go that count as mutating: X=\"a v9\"; git tag --sort=$X, and git tag --format $(cat f). Extend the gitTagListsOnly doc comment with one sentence saying a word the shell may split keeps a call outside list mode mutating. Unverified: that the new rows fail against the current code when run through lym gate test; the fork drove the case through real git, not through the Go test."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/burlerengine/doc.go:279
    summary: The package doc says any git tag with no tag-writing option that names no tag or runs in list mode passes, but an unparsed short-option cluster such as git tag -ln still counts as mutating.
    fix: "Reword internal/burlerengine/doc.go:279 to name the exception, for example: A `git tag` with no tag-writing option or short-option cluster that names no tag or runs in list mode passes too. If F1's fix lands, add that a word the shell may split keeps it mutating outside list mode."
---

### [BLOCKING] A shell-split option word lets a tag write pass the audit

**Location:** `internal/burlerengine/cluster.go:680-701`, called at `cluster.go:332`

**Issue:** `gitTagListsOnly` now passes any call where no word marks an operand.
It receives only `invocation.args` and never consults `invocation.splitting`.
For `X="refname v9"; git tag --sort=$X`, `shellVariables.expand` (`shellwords.go:177-183`) leaves `$X` unexpanded because its value holds a space, and marks the word as splitting (`shellwords.go:79-80`).
The audit sees one word starting with `-`, so `hasOperand` stays false and the call passes.
The shell splits it into `--sort=refname` and `v9`, and git creates tag `v9`; the code-correctness fork confirmed this against real git in a throwaway repository.
`--$X` and a value skipped as `--format`'s or `--sort`'s, such as `$(cmd)`, reach the same hole.
Before the diff these calls had no list-mode option and counted as mutating, so this is a regression.
The change description says its design errs toward a halt rather than a missed tag write; this case is the missed write.
`gitBranchReadsOnly` has a similar gap for `git branch --sort=$X`, which predates the diff and is outside its scope.

### [LOW] The package doc omits the short-option-cluster exception

**Location:** `internal/burlerengine/doc.go:279`

**Issue:** The new sentence promises that every `git tag` with no tag-writing option that names no tag or runs in list mode passes.
`gitTagListsOnly` still returns false on any unparsed short-option cluster (`cluster.go:694-695`), so `git tag -ln` counts as mutating.
The function doc states that exception at `cluster.go:679`; the package doc does not.

## Rejected

None of the forks' findings were rejected.
The code-scope lens found every change traced to the goal's two points and raised no finding.

Handler checks that raised no finding:

- Redirections such as `2>/dev/null` and `> file`, a quoted `--format` value holding spaces, and a trailing `#` comment all reach `gitTagListsOnly` as a no-operand list call, since `splitShellSegments` drops the redirection and its target, keeps a quoted run as one word, and drops a comment (`shellwords.go:353-381`).
- Handling of `--`: a bare trailing `--` passes, an operand after `--` keeps the call mutating, `-l -- v1` passes, and `--sort --` takes `--` as the value, which matches git.
- A writing option abbreviated as `--del`, or a writing option with no operand, cannot write a tag without a tag name.
  A writing option with an operand still counts, since the operand sets `hasOperand`.
- The commit's `Root-Cause:` trailer names the defect the diff removes.
  The `two-way` door and the `burlerengine` blast radius fit a change confined to the audit's verdict.
- No test row was loosened or removed.
  The new rows extend the existing table test.
