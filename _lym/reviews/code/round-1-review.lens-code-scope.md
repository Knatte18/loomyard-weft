```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, tracing each change in the diff to the Goal point that asks for it.

**Decisions.** The answer key is the decision record alone. It has no `Added after Discussion` entries.
- **G1:** gitrepo's branch listing must not fail the whole teardown on a loose ref file that is briefly empty while another git process writes it (`decision-record.md:6-15`). The Idea proposes two ways to get there: retry the read, or list through `git for-each-ref`.

**Changes and what they trace to.**
- **C1 — the lock-file filter.** `refsWithoutLockFiles`, its `ReadDir`, the constants `refsDir` and `lockFileSuffix`, and the wiring in `openGoGitWithUnvalidatedBranchConfig` (`gogit.go:45-50`, `gogit.go:122`, `gogit.go:127-153`).
  - This builds G1. The empty file in the report is the `&lt;ref&gt;.lock` that go-git's walk reads (`dotgit.go` `walkReferencesTree` → `readReferenceFrom`, which returns `ErrEmptyRefFile`). After the change, the branch listing no longer fails on it.
  - It takes neither of the Idea's two ways. The Idea is phrased as an option, and the Goal's outcome is met, so this is no scope finding. The reason for choosing differently is recorded in `_lym/landing/summary.md` under `## Design decisions`. No PATTERN entry forbids the Idea's ways, so no `Pattern-Departure:` trailer is required.
  - The fix also reaches `TagRefs` and the other go-git ref walks, and stops a written lock file from being listed as a branch named `&lt;ref&gt;.lock`. Both effects come from the same filter that builds G1, not from separate unrequested work.
- **C2 — comments.** The new `doc.go` bullet (`doc.go:40-42`), the `gogit.go` file header (`gogit.go:5-6`) and the extra line in the `openGoGitWithUnvalidatedBranchConfig` doc comment (`gogit.go:80`). These are forced by C1, which would leave the old descriptions stale.
- **C3 — test.** The lock-file rows added to `TestReportReads`'s BranchRefs step (`reportreads_integration_test.go:139-158`). This is forced by C1, as the regression check for the fix.

**Each decision and the changes that build it.**
- **G1:** C1, with C2 and C3 forced by it.

**Findings:** none. Every change traces to G1 or is forced by C1, and G1 is built.

Tool calls: none. Throwaway repositories created: none.
