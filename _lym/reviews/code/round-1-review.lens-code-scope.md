```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I mapped each change in the diff to the board entry's goal points and checked for unrequested scope.

**Per change:**
- **Change A**, Weaver batch stencil step 2 (`contracts/stencils/weaver/weaver-template-batch.md:85-88`). It replaces "read every target and `Uses:` file" with a bounded read: targets up front, `Uses:` on demand as a span. It traces to goal point G1, the Weaver rule.
- **Change B**, Webster implementer FRESH-READ header (`contracts/stencils/webster/webster-body-implementer.md:7-8`) and step 2 read paragraph (`:59-64`). The same bound. It traces to goal point G2, Webster's matching rule.
- **Change C**, two allowlist entries for `docs/research/platform/account-dir-trials/`: `internal/fslink/linkcalls_enforcement_test.go:29` and `internal/lymcwd/enforcement_test.go:126-129`. They trace to no goal point. No traced change forces them, because neither stencil edit touches Go code or the trial binaries. They are forced by the merge base `07a2b723b`, which added the trial binaries' `os.Symlink`/`os.Getwd` calls. No `Pattern-Departure:` trailer explains them. The verdict is none.

**Per goal point** (decision record alone; the record has no `Added after Discussion` entries):
- **G1**, bound the Weaver implementer's read for a long target list (`contracts/stencils/weaver/weaver-template-batch.md`): built by Change A.
- **G2**, bound the same rule in Webster's `webster-body-implementer.md`: built by Change B.
- The `## Idea` offers two alternatives, "files the card changes in full, the rest on demand" or "a card size limit at Plan". The first is an acceptable way to satisfy the goal by itself, and the diff takes it. Leaving out the card size limit is no scope gap.
- The Seen line says `gate-target-list-read-cost` "leaves this read rule as it is". That describes another task. It asks nothing of this diff, and the diff makes no gate change against it.

**Findings:**

1. **MEDIUM, scope.** At `internal/fslink/linkcalls_enforcement_test.go:29` and `internal/lymcwd/enforcement_test.go:126-129`: commit `117927ce1` adds allowlist entries for `account-dir-trials/` that no goal point licenses and no traced change forces.
   - Main already carries both entries, and the fslink `Why` text differs from main's.
   - Evidence:
     - `git show main:internal/fslink/linkcalls_enforcement_test.go` line 29 holds a different `Why` for the same key.
     - `git log 07a2b723b..main` shows `3229d5a47` touching these files.
     - `git merge-tree --write-tree main HEAD` reports `CONFLICT (content)` in `internal/fslink/linkcalls_enforcement_test.go`.
   - The commit message `117927ce1` has a subject only and no body or trailer explaining the out-of-scope change.
   - `_lym/landing/summary.md` does not mention it either: Blast radius reads "stencils".
   - Fix: take main's entries instead of the branch's own, so the fslink `Why` matches main byte for byte and the merge is clean. Name the guard fix in the change description as a fix to a guard break the base brought in.

**Tool calls:** none. My context already held the diff pieces, the commit log, main's copies of both test files, the merge-tree result and the decision record.

**Throwaway repositories created:** none.
