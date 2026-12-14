```yaml
lens: fix-code-correctness
outcome: reported
```

**Task:** fix-code-correctness check of the F1 and F2 change set.

no findings

**What I checked**
- `gitTagListsOnly` with the seeded `hasOperand`: the plain path, the `--` path, the list-mode path and the writing-option early return all behave as its comment states. The only caller passes `invocation.splitting`.
- The three new `true` rows are the ones the red run showed failing before the fix.
- Letting a split word through in list mode holds up on git 2.53.0. Adding `-d` or `-f` to `-l`, `-n`, `--contains`, `--merged` or `--points-at` was refused each time, as was `-a -m` with `--contains`, and no tag changed.
- The new doc lines in `doc.go` match the code.

**Side notes, not findings under the rubric**
- The new `false` row `git tag -l $X` was never seen failing. The red-check rule covers every added test, so break the list-mode pass once (`return listMode || !hasOperand` to `return !hasOperand`) and run it before reporting.
- A split word placed before the list option can still swallow it: `X="v9 -m"; git tag $X -l` would run as `git tag v9 -m -l`. This comes from reading the code, not from running git. The fix did not make it worse.

**Extra calls**
- One Bash call: ran real `git tag` in a throwaway repository, because my context had no evidence that git refuses write options in list mode. I created `.scratch/gitcheck-fix-code-correctness` and removed it in the same call.
