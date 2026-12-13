```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to the board entry's goal points.

**Decisions.** The answer key is the decision record alone, with no `Added after Discussion` entries and no Rulings. Its goal points are under `## Goal` in `_lym/discussion/decision-record.md`:
- **G1:** resolve simple variable assignments made earlier in the same command when the audit maps a `git -C` directory to a created repository.
- **G2:** where that is not possible, tell the fork in its prompt to write literal paths.
- **G3:** name the unresolved directory in the error.

**Changes, each traced to a goal point or forced by one**
- **C1 traces to G1.** Variable expansion was added:
  - `shellWord`, `shellVariables.apply` and `expand`, `shellVariableReference`, `isAssignmentSegment`, `isShellName` and `isShellNameByte` in `internal/burlerengine/shellwords.go`.
  - `splitShellSegments` now returns `[][]shellWord` and records the expandable `$` offsets.
  - `runsMutatingGit` calls `variables.apply` on each segment (`cluster.go:225-227`).
  - Expansion covers every word, not just the `-C` operand. That is forced by the second reported command, which needs `$B/main` as a `-C` operand and `$B/wt` as the `worktree add` operand, so the worktree gets recorded. Expanding push destinations and `cd` follows from the same per-word method.
- **C2 traces to G3.**
  - A `directory` field on `mutatingGitCommand` (`cluster.go:137-139`).
  - `describeGitDirectory` (`cluster.go:259-273`).
  - `forkViolation` appends `, run in <directory>` (`cluster.go:838-842`).
  - It names the directory for every `ruleOutsideCreated` count, resolved or not. That is a superset of "the unresolved directory" with the same purpose.
- **C3 is forced by C2.** `runsMutatingGit` now returns a `mutatingGitCommand` instead of `(pushFrom, rule)`, and the local in `mutatingGitCommands` is renamed `found` to `counted`. Both are needed to carry `directory` (`cluster.go:182-257`).
- **C4 traces to G2.** `burler-cluster-fan.md` (boilerplate) and `burler-fix-self-check.md` (lines 54-58) now tell the fork to name a throwaway repository by its literal path, or by a variable set earlier in the same command in a plain `NAME=value` segment. They also list the forms that cannot be resolved.
- **C5 is forced by C1 and C2.** `doc.go` gains lines 324-325 on the directory named in the error, and lines 333-336 on which variables resolve. These keep the package doc true.
- **C6 is forced by C1.**
  - It moves `splitShellSegments`, `isAnchoredShellPath` and `resolveShellPath` unchanged into `shellwords.go`, apart from the `shellWord` change in C1.
  - It drops `internal/burlerengine/cluster.go` from the ratchet in `cmd/lym/filelength_test.go`.
  - `cluster.go` was listed at 1005 and may only shrink, so the C1 and C2 code could not be added to it. It is now 916 lines, under the cap, so the file-length rule requires the entry to go.
- **C7 is forced by C1 and C2.** Test edits in `cluster_test.go`:
  - The existing error row at line 309 now includes the directory.
  - The push-after-ln way-forward at line 338 now prints the expanded `/wt/.scratch/exp2/r`.
  - A new `$R` error row (lines 312-324) pins G3.
  - New scope rows (lines 736-751) pin G1. These include both reported commands and the cases that must still count.

**Goal points, each with the changes that build it**
- **G1:** C1, with C5, C6 and C7.
- **G2:** C4.
- **G3:** C2, with C3, C5 and C7.
  - The goal's "so the halt does not send the operator to inspect a target that was never touched" is not taken further: a `$R` count keeps the inspect-the-target way forward, which `cluster_test.go:323` pins.
  - That is correct, since an unresolved `$R` may be the target. The goal point asks only to name the directory, and the diff does.

No change traces to nothing, and no goal point lacks a change.

**Findings:** none.

**Tool calls:** none. Every hunk, the decision record, the board entry, `cluster.go`, the tests and the file-length rule were already in my inherited context.

**Throwaway repositories created:** none.
