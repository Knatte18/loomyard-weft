```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge each proposal the fixer carried out as proposed (fix-proposal lens).

**MEDIUM — F2 also makes lym's checkouts fail, and the description only names the commit side**
- Changed text: `neutralFilterValues` in `internal/gitexec/confine.go` no longer overrides `required`. In `doc.go`, a required filter "fails the call instead of passing content through unfiltered". In `_lym/landing/summary.md`, it "fails the git call instead of storing unfiltered content".
- The review's case is the clean side, where a pass-through stores plaintext. On the smudge side a pass-through was harmless: it left pointer or encrypted blobs in the worktree and lost no data. Under the fix, any checkout, branch switch, merge or `lym fabric checkout`/`add` that writes a path covered by a locally required filter now dies. That covers git-crypt and `git lfs install --local`.
- Evidence: in a throwaway repository with git 2.53, a local `filter.x.smudge=cat`, `filter.x.required=true` and `*.e filter=x`, running `git -c filter.x.smudge= checkout -- a.e` gave `fatal: a.e: smudge filter x failed` with exit 128.
- The doc and summary describe only the commit side, so the merging operator is not told that every lym checkout in such a repository now fails. No `-c` can keep `required` for clean and drop it for smudge, because it is one key. So this is about the stated behaviour, not the mechanics.

**Other proposals: no case found**
- **F1:** `at < 0` still rejects keys that have no subsection, such as `filter.x` and `merge.renormalize`.
- **F3:** a `cwd` outside any repository falls back to `cwd`, and global origins are absolute.
- **F7:** a global `git lfs install` sets `process`, so the common setup is not refused.
- **F8:** a valueless operator entry is re-emitted exactly as git would read it from the file.
- **F9:** a temp file left in the hooks directory is never run as a hook, and `hook.go` still holds `MkdirAll`, so its allowlist entry is still needed.
- **F5, F6, F10, F11:** each wording matches the code as changed.

Throwaway repositories: I created `.scratch/gitcheck-fix-proposal` and removed it.

Tool calls:
1. One Bash call made the throwaway repository to check git's smudge behaviour for a required filter with an emptied command, which my context did not cover (the fixer checked only the clean side).
