Task: check the fix set (F1 in `contracts/orchrole/orch-role.md`, F2 in `_lym/landing/summary.md`) for code correctness.

The fix changed no code and added no test, so there is no function, branch, caller or test to run.

- **F1:** one added line under `## The autonomy module's mail`: "A forward file that no longer exists names an item already settled or past its retention, and needs no action." It matches the code behavior in the review. `removeForward` deletes a question's file when its relay entry goes, and `pruneFiles` deletes any other file a week after its last write (`prune.go:17-20`, `prune.go:27-46`). The line sits in plain template text, outside any `{{- if}}` block, so rendering is unaffected.
- **F2:** the changed wording is "A file a live relay entry records by path stays past the bound". It matches `prune.go:33-37`, where only an entry with a non-empty `Path` marks its file live. The later "Entries written before this change carry no path" bullet stays consistent with it. `lym loom validate-description` answered `ok: true`.

No findings.

Tool calls: none. My context already held every file the lens needed.
