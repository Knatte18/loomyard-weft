# Skip the code side's .lym in the worktree-clean check

The worktree-clean precondition no longer counts the anchor's `.lym` directory on the code side as an uncommitted code change.
`.lym` holds machine-local records, logs and traces written by the tooling itself, and git never tracks it.
Until now the code-side `git status` relied on the shared `.git/info/exclude` line to hide it.
When that line was missing, for example after a sibling worktree's unwire stripped it or while `.lym` was still a real directory, the check refused with `uncommitted code changes: ?? .lym/`.
That halted a fresh run before any work, and the refusal's advice to commit or stash code changes did not fit.

Closes #515

## Design decisions

- `fabricengine.Clean` passes the never-committed structural directories (`fabriclayout.StructuralNeverCommittedDirs`, which is `.lym` alone) as exclude pathspecs at the anchor on the code side.
  This uses the same pathspec builder as the records-side exemptions, so a subpath anchor is covered too.
  The check no longer depends on the exclude file, so the refusal needs no wording for this cause.
- Only `.lym` is skipped on the code side.
  `_lym` stays counted there: its content is checked on the records side, and a tracked `_lym` on the code side would be a real change.
- The regression assertion, `assertCodeSideDotLymIsExempt`, runs in the existing lym-state step of `TestHub` and in `TestCheckResolved_LymOwnStateIsExemptBelowASubpathAnchor`, so it covers a root-anchored and a subpath-anchored hub.
  It strips the `.lym` exclude line, confirms git lists `.lym` as untracked, and asserts the precondition still passes.

## Merge danger

**Door:** two-way
**Blast radius:** preflight
