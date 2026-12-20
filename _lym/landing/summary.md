# Fold the hardencli tests into one sandbox flow over one hub

`internal/hardencli` ranks among the costliest Go test packages by the processes and git calls its tests start.
Its tests now build one hub fixture instead of two, and fewer pair worktrees. The change is test-only.

| `internal/hardencli` | before | after |
| --- | --- | --- |
| processes | 426 | 279 |
| git calls | 425 | 278 |
| top-level tests | 2 | 1 |

The before figures are the package's recorded cost baseline, and the after figures are one run on the branch,
both with the same test selection on Linux.

## Design decisions

- `TestSandboxNew_DeploysInsideTenter` is gone as a separate test.
  Its rules are now steps of `TestSandboxVerbs` on the hardener worktree:
  on Linux, a refusing tenter refuses `sandbox new` without a deploy where the kernel enforces tenter's grants,
  and the first successful `sandbox new` checks whether the deploy runs inside or outside tenter.
- The refusal steps share one pair worktree, which first holds no seed, then a darn seed, then a sandbox root too.
  A failure in the no-seed and darn-seed step now ends the flow, since the next step builds on that worktree.
- `TestSandboxVerbs` is no longer parallel on any OS, because it sets `PATH` on Linux to put a stub tenter first.

## Merge danger

**Door:** two-way
**Blast radius:** tests
