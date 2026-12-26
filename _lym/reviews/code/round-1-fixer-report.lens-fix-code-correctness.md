```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the fix changed (`internal/quarrycli/move.go`, help text and the dangling-link refusal).

no findings

- **Refusal:** for `.scratch/notes/l.go` linking to a missing file, `EvalSymlinks` fails and `name` is still `notes/l.go`. `Lstat` then reports a link, and the message holds `<anchor>/.scratch/notes/l.go`. A worktree destination gets `<worktree>/<name>`, and a failed `Lstat` skips the branch as before. No caller or signature changed, and the searches in the parent's context showed no test asserting this message.
- **Help text:** with the anchor at `sub`, `sub/.scratch/x.go` is local to the scratch link, so it is written through the link's root. The guard run passed after the edit, and about 1500 bytes is under the 2000 cap.
- **Tests:** the fix added none.

I made no tool calls and created no throwaway repository.
