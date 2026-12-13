```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, find what reads or asserts it, and check whether the diff leaves any of it wrong.

**Per change, the affected set found, covered or not**

1. **`runsMutatingGit` signature: two strings become a `mutatingGitCommand`.**
   - Callers: `mutatingGitCommands` (cluster.go:182-191) is its only caller. It is updated, so this is covered.
   - Callers of `mutatingGitCommands`: `forkViolation` (cluster.go:816, 837) and the tests (cluster_test.go:567, 757, 798). The `.command`, `.rule` and `.pushFrom` fields are kept, so these are covered.

2. **New `directory` field and `describeGitDirectory`; the `forkViolation` message gains `, run in <dir>`.**
   - Test that asserts the message: `TestAuditClusterRound` (cluster_test.go:309, 322). Updated, so covered.
   - A grep for the message text finds no other test, doc or fixture outside burlerengine. Covered.
   - Package doc: doc.go:266-267 is updated. Covered.

3. **Variable expansion changes what the way-forward prints in `push from %s`** (`$S/r` becomes `/wt/.scratch/exp2/r`).
   - Test: cluster_test.go:338 is updated. Covered.
   - Docs: none name the old form. Covered.

4. **The audit's accepted set grows: same-command `NAME=value` variables are expanded.**
   - Doc comments: cluster.go:159-160 and doc.go:276-280 are updated.
   - Prompt stencils: burler-cluster-fan.md and burler-fix-self-check.md are updated, and their wording is identical.
   - Not covered: both docs and both stencils leave out one way a variable is forgotten. See F1.
   - Other stencils that mention throwaway repositories: engine/claude/edit-directive.md:19 and engine/codex/edit-directive.md:19 only say where such a repository may live. They need no change.
   - Other copies of the fork boilerplate: none. A grep finds the boilerplate only in burler-cluster-fan.md.
   - The docs/research sonnet-review files that mention throwaway repositories are reports of past runs, which the rules exempt.

5. **`splitShellSegments` now returns `[][]shellWord`.**
   - Callers: only `runsMutatingGit`, through `variables.apply`. Covered.
   - `internal/shuttleengine/bashlookup` has its own unexported `splitShellSegments`. It is a separate function and is not affected.

6. **`splitShellSegments`, `isAnchoredShellPath` and `resolveShellPath` move to shellwords.go; the cluster.go ratchet entry is removed.**
   - cluster.go is now 916 lines. Under PATTERN-file-length, a listed file that reaches the cap leaves the list, so the entry's removal at filelength_test.go:35 is correct.
   - The new shellwords.go (268 lines) is under the cap and needs no entry. Covered.
   - docs/research/codex/stencil-engine-audit-2026-10-24/report.md:108 cites `cluster.go:231`. It is a dated research report, so it is exempt.

7. **PATTERN entries.**
   - The rendered directive declares no PATTERN change, so none needs to land.
   - PATTERN-code-conventions: the new doc.go text describes this package's own audit, not a rule for other code. Compliant.
   - PATTERN-sole-parsers background: shell commands are not among its formats. No finding.

8. **Commit message.**
   - The `Root-Cause:` trailer names the defect the diff removes: `-C` and `cd` operands were not expanded.
   - The file-length claim (cap reached, entry removed) matches the diff.
   - The commit has no `Pattern-Departure:` or `Loosened-Check:` trailer. The one changed assertion, the way-forward path at cluster_test.go:338, is updated to an exact new value, not loosened.

**Findings**

- **F1.** Severity: LOW. Class: consistency.
  - Locations: contracts/stencils/burler/burler-cluster-fan.md:10, contracts/stencils/burler/burler-fix-self-check.md:22-26, internal/burlerengine/doc.go:333-336 (diff lines), internal/burlerengine/cluster.go:159-160.
  - Summary: the fork rule and the doc comments do not say that a variable set correctly is still forgotten once a later segment names it bare. A fork that follows the prompt exactly can still be counted.
  - Evidence: `shellVariables.apply` (shellwords.go, diff lines 395-398) deletes every name a non-assignment segment holds as a word or as a `NAME=` prefix. So in `d=.scratch/gitcheck-x; git init $d; git -C $d commit -m d; git -C $d log; git -C $d tag v1`, the bare word `d` forgets `$d`, and the later tag counts as a write outside every created repository.
  - Only the change description (summary.md design decisions) admits this over-forgetting.
  - The stencils list only "another command, by a loop or read, or from `$(...)`". doc.go:336 and cluster.go:160 say "set any other way". None of them mentions `export`, a prefix assignment, or a later bare mention.

Tool calls:
1. grep for stencils, docs and tests that hold the throwaway-repository or message text, and for references to cluster.go and shellwords. The manifest covered no files outside burlerengine.
2. Read the throwaway lines of the edit-directive stencils, searched for tests that pin the stencils, located the boilerplate copies, and read doc.go:255-295. The manifest held only doc.go's diff hunks.
3. Checked PATTERN-sole-parsers and PATTERN.md for shell rules, read the context lines of burler-fix-self-check.md, and checked docs/ for references to the audit. None of these were in the manifest.

I created no throwaway repositories.
