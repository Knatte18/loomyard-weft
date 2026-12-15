---
round: 1
focus:
  - "internal/battencli/window.go and wire.go: does the new logic skip the automatic window only for a root-driven beam's own worktree, and do explicit `lym reed window` / `lym reed attach` still open one? Check every call site that opens a window automatically (create, reopen, resume), not only the one edited."
  - "internal/battencli/window.go: how is 'root-driven' determined, and does it match the definition used by `lym beam create` (root_driven: true) elsewhere? Check a beam whose worktree layer sets window_placement: next, and a non-root-driven beam, for unchanged behaviour."
  - "internal/battencli/reopen_window_test.go: do the new tests exercise the changed path (root-driven skip, explicit request still opens, non-root-driven unchanged) and would they fail without the fix?"
  - "internal/battenshed/template.yaml, doc.go and docs/overview.md: do the template and docs wording agree with the implemented behaviour, and does the template change alter defaults for non-root-driven beams?"
  - "cmd/lym/filelength_test.go: was a file-length limit raised or loosened to fit the change, and is that justified against the repository's rules?"
  - "Scope against the issue: the decision record has empty Scope and Decisions sections, so judge the diff against the Goal text (skip the window versus a new window_placement value). Check that the chosen approach is consistent across code, template and docs, and that commit messages state any departure."
---

Seed focus for round 1. The record gives only the imported issue, so the entries check the diff against that Goal and the repository's own rules.
