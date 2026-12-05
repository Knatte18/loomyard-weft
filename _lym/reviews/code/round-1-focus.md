---
round: 1
focus:
  - "internal/notebooklint/changed.go, notebook.go: does the changed-notebook set cover only notebooks the range adds or modifies (renames, deletions, untracked and uncommitted files, a missing merge base), so an untouched notebook is never judged or rewritten?"
  - "internal/notebooklint/notebook.go: does stripping clear outputs and execution counts for every cell type the decision record names, and does the rewrite preserve all other notebook content and key order, so the diff to a stripped notebook is limited to outputs?"
  - "internal/notebooklint/notebook.go: how are malformed JSON, unusual nbformat versions, and notebooks with no trailing newline or non-ASCII text handled; is a failure path reported rather than silently skipped or corrupting the file?"
  - "internal/loomcli/stripnotebooks.go, cli.go: do flag handling, the --base default, exit codes and error reporting match the way forward the verify gate names, and does the verb write only the notebooks the change touched?"
  - "internal/loomshed/verifygate.go: does the notebook check run before any test as claimed, and fail only on a changed notebook holding outputs; how does it behave with no notebooks, an unreadable base, or a deleted notebook?"
  - "internal/loomshed/doc.go, seam_enforcement_test.go and pattern/PATTERN-gate-slot.md: does the loomshed import-allowlist change and the PATTERN entry fit the repository's own rules, and are docs the change requires (docs/overview.md, doc.go) landed with it?"
  - "internal/heddleengine/shipped.json and store_test.go: does the shipped agents-file entry say that a notebook is edited only when the task names it, that agents read cells and never outputs, and that the strip verb is named; does the text avoid naming the tooling that wrote the change?"
  - "Commit messages and the change description: does each claim (only changed notebooks, nbformat-style rewrite, gate order) hold against the diff?"
  - "New tests in internal/notebooklint and internal/loomshed: any duplicate or per-helper coverage that a broad test already holds, tautological expectations computed by the code under test, or a critical behavior with no test (a gate that refuses a dirty notebook, a strip that must not touch an unchanged one)?"
---

Seeded from the decision record's operator decision and the range's file list.
The record's other sections are empty, so the board entry under `## Goal` is the measuring stick.
