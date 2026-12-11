```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the fixer's change set (the F1 comment rewrite in `internal/loomcli/raddlewiring.go`) through the fix-code-correctness lens.

The fix changes only a comment. It changes no function, branch, signature or test, so there is no caller to recheck and no test to red-check.

**MEDIUM: the new comment says every filing releases its tasks, which is false for some filings**

- **Changed text:** `internal/loomcli/raddlewiring.go:249-250`:
  "// The filing write releases the filed tasks,
  // so a filed task's run may already have started when the parent reads this warning."
- **Why it is wrong:** The comment says the filing write always releases the filed tasks. The code releases them only for filings that are not beam-shaped, and even then not the parts under a park.
  - A beam-shape filing files every part draft. Its parts are released later by the separate `ReleaseParts` seam, after `CreateBeam`, and that happens after this warning loop runs.
  - A parked part stays draft in every shape.
- **What still holds:** The conclusion "may already have started" is true for the tasks that are released. For a beam filing the cause the comment gives is wrong, though the "may" keeps the conclusion from being false.
- **Evidence:**
  - `internal/loomshed/raddlefile.go:443` sets `ReleaseParts: proposal.Shape != raddleparser.ShapeBeam`.
  - The godoc of `internal/boardengine/raddlefile.go:106-107` reads: "With f.ReleaseParts the write releases every part that stands under no park, and a parked part stays draft; without it every part is filed draft."
  - `internal/boardengine/raddlefile.go:155-158` returns `unparkedParts` only when `f.ReleaseParts` is set.
- **Possible rewording:** "The filing write may release the filed tasks, so a filed task's run may already have started when the parent reads this warning." Another option is to name the condition: "Unless the filing is held for a beam, the filing write releases its unparked tasks, so ..."

I created no throwaway repositories.

Tool calls:
1. A grep of `FileRaddle` in `boardengine/raddlefile.go`, to check the comment's release claim. My context did not hold `FileRaddle`'s body.
2. A grep of the release markers in that file, to find the release lines after the first grep missed them.
3. A Read of `boardengine/raddlefile.go:86-175`, for `FileRaddle`'s godoc and the conditional release.
4. A grep of the `ReleaseParts:` settings, to confirm that beam-shape filings set it false. My context did not hold `loomshed/raddlefile.go`.
