```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer carried out (F1, F2, F3).

**MEDIUM: F1, the no-parent sentence in `contracts/stencils/darn/darn-fragment-report.md`** ("With no parent, delete it before you end the run, and name in the report the commit that holds it.")

- **What is wrong:** the commit this names lives only on the task branch. A squash landing leaves that commit, and the delete after it, out of the parent's history. The landed report then names a hash that the parent branch cannot reach, and once the task branch or its archive is gone, the operator has no program for the runs the report calls "not yet made".
- **Evidence:** `internal/landingqueue/queue.go:63` says "otherwise the landing squashes.", and `internal/landingshed/finalize_pr.go:36` says an at-once parent "always squash-merges". The recent first-parent history of the base is linear single-parent commits. I did not read which condition selects squash for an ordinary run.
- **Where it comes from:** the fixer added this sentence; the reviewer's proposal did not cover the no-parent case. The with-parent path is unaffected, because a squash there drops the temporary program from the parent's history, which is wanted.

F2 and F3: no findings. The only reference to the glyph audit outside its folder that my search found is the index line at `docs/research/README.md:319`, which does not depend on the deleted tables.

Tool calls (3 of 6; I created no throwaway repository):

1. `git log` on the base plus `grep` for squash and for references to `glyph-audit-2026-10-17`: my context lacked the history shape and the outside references.
2. `grep` for `--squash` in `internal`, `cmd` and `docs/overview.md`: my context lacked how landing merges.
3. `grep` for squash in the landing packages: the second call did not reach the landing code.
