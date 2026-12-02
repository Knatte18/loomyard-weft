---
round: 1
focus:
  - "internal/heddleengine/render.go, seam.go, target.go: with no AGENTS.md, does the codex-file render hold only the heddle entries aimed at it, and with an AGENTS.md does it hold that content followed by the entries? Check for any remaining path that reads CLAUDE.md."
  - "internal/heddleengine/importrecord.go deleted: does any caller, doc or test still reference the removed code or its behaviour (assert-no-callers), and does the deletion go beyond what removing the CLAUDE.md fallback licenses?"
  - "internal/shuttleengine/codexengine/instructionfiles.go: does the reworded claudeFileIsUnread exception leave a Codex session in a heddle-rendered worktree with no CLAUDE.md, neither copied nor pointed to, while sessions in non-heddle worktrees still get the pointer?"
  - "internal/heddlecli/verbs.go and docs/overview.md, heddleengine/doc.go: do help text and docs now state where the codex file's content comes from and no longer document the CLAUDE.md fallback? Check for tooling names in repository docs."
  - "Tests removed in render_test.go, seam_test.go and cli_integration_test.go: does each removed assertion cover only the dropped fallback, or is other behaviour left unguarded (loosened checks, test economy)?"
  - "Commit messages in the range: any Root-Cause, Loosened-Check or Pattern-Departure trailer needed and present; the change description's claims against the diff, including its Merge danger door and blast radius."
---

Seed focus from the diff stat and the decision record; no round has been judged yet.
