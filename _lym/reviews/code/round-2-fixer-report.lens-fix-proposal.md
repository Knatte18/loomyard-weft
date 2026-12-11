```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F1 proposal (rewrite of the steps-warning comment at `internal/loomcli/raddlewiring.go:249-250`) that the fixer carried out as proposed.

**MEDIUM: the rewritten comment says the filing write releases every filed task, which is not always true.**
- **Changed text:** `internal/loomcli/raddlewiring.go:249`, now `// The filing write releases the filed tasks,`
- **Summary:** The comment, worded as the review proposed, says the filing write releases the filed tasks. The code releases them in that write only for a non-beam filing, and even then only the parts that stand under no park. A beam-shape filing's parts, its project entry and any parked part are filed draft. The proposal stated a narrower code fact as a general one.
- **Evidence:**
  - `internal/boardengine/raddlefile.go:155-156` returns a released set only `if f.ReleaseParts`, and that set is `unparkedParts(store, f.Parts)`. That excludes parked parts and the `f.ProjectEntry` slug.
  - `internal/boardengine/raddlefile.go` FileRaddle's own doc says: "With f.ReleaseParts the write releases every part that stands under no park, and a parked part stays draft; without it every part is filed draft."
  - `internal/loomshed/raddlefile.go:443` sets `ReleaseParts: proposal.Shape != raddleparser.ShapeBeam`. A beam filing's parts are released later through the separate `ReleaseParts` seam (`raddlewiring.go:263`), after `CreateBeam`.
  - The concrete case: a beam-shape filing. When this `File` seam sends the warning, nothing is released yet, so the parent does hear of the steps before any run starts. The comment's "may" clause still holds there, but its premise sentence is false.
- **Suggested wording:** "A filing other than a beam's releases its unparked parts in the filing write, so a filed task's run may already have started when the parent reads this warning."

Tool calls I made, since my context lacked FileRaddle's body and the `ReleaseParts` setters:
1. A grep of FileRaddle in `internal/boardengine/raddlefile.go` for release and draft handling.
2. A sed of `internal/boardengine/raddlefile.go:100-175`, plus a grep of the non-test `ReleaseParts:` assignments under `internal/`.

I created no throwaway repositories.
