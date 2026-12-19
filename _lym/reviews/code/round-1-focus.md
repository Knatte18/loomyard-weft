---
round: 1
focus:
  - "internal/gateslot/redfirst.go ProseOnly: does the `.md` extension test match the record's rule that the gate passes only a diff that changes no code? Check which `.md` paths in this repository and in a hub's repository are read as code or as test input (embedded stencils, testdata fixtures, files tests parse) against the record's wording, and how deletions, renames from a code file to `.md`, and extension-only path names come out."
  - "internal/loomshed/redfirstgate.go exempt: is the diff from env.VerifyMergeBase to HEAD the task's own committed change in every state the gate meets (parent merged into the branch, a recorded merged tip, the parent-branch fallback, uncommitted files, the Final call and a held tree that a later commit changes)? Does a merge base or diff read error now fail a bug entry in a case that ran the check before?"
  - "Places that describe or enumerate the red-first gate's passes: do any still say a bug entry needs a test or a parent record, with no prose-only case? Look at the comment above the `red-first` row in contracts/recipes/darn-recipe.yaml, internal/loomshed and internal/gateslot doc comments, contracts/specs, and the stencils and recipe prompts that tell a writer or reviewer to ask for `No test seam`, including the whole of contracts/stencils/darn/darn-fragment-bug-entry.md for agreement with its new sentence (the test requirement and the Root-Cause trailer)."
  - "internal/loomshed/redfirstgate_test.go and the wiring in internal/shedrecipe/entries_gate.go: do the new rows fail without the change and check that nothing ran on the pass, and does a production run (internal/loomcli/wiring.go, darnwiring.go) hand the gate a non-nil merge base reader?"
---

Seed focus only; no round has been judged yet.
The diff is one commit: the pass itself, its wiring and test row, and the prose that states it.
