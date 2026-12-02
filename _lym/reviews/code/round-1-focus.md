---
round: 1
focus:
  - "internal/boardengine/intakeguard.go and board.go: does every write path from an intake strand pass through the guard, and does the guard refuse each change D5 lists (task creation, promotion, release, status change, removal, merge, run_settings, fold into a task, added type label)?"
  - "internal/boardengine/intakeguard.go: does each refusal name the way forward D5 assigns it (new note, import as new note, the four outcomes, the strand's end)?"
  - "outsider_text in boardengine (store.go, replay.go, task.go, intake.go): is it set only by import, intake-strand writes and merge, never cleared, never settable by an upsert payload, and sticky in replayFields on a replay onto a moved origin?"
  - "internal/boardcli/intake.go and intakestart.go: do list and import from the strand write their verdicts into the record before any issue text prints or the board is written, and does a failed verdict write print nothing and write nothing? Do GitHub reads run before the board write lock, and does a failed trust read refuse the write?"
  - "internal/boardcli/intakestart.go: do the live-strand and owner-machine refusals name what D2 requires, and does start cover every open issue?"
  - "internal/intakeagent (agent.go, record.go): record contents and lock, 30-minute timeout extended by usage-limit waits, nearest live orch as parent, conclude calls; compare against dobbyengine/tidy.go as the model."
  - "internal/hubissues and internal/githubclient: author logins, GET /user token login, and the trust verdict treating an unreadable author as untrusted; PATTERN-github-auth (reads via githubclient, only intake verbs close an issue)."
  - "contracts/stencils/beam/beam-template-intake.md and contracts/orchrole/role-intake.md: the stencil carries the four outcomes, the refused-fold-imported-as-new-note rule and the done line; role-intake.md keeps only the orch's part with no rule dropped or weakened beyond what D2 moves."
  - "Tests (boardengine/intakeguard_test.go, boardcli/intakestrand_test.go, intakeagent/agent_test.go, hubissues_test.go): do they cover the D5 acceptance bullets without duplicating each other, and are any tautological or per-helper where a broad test already covers the case?"
  - "Scope: the diff's edits to shuttleparity, agentconfig, lymdirs, docs/overview.md and pattern/PATTERN-lym-files.md against the decision record; and commit messages for trailers and tooling names in repository docs."
---

Seed focus drawn from the decision record's D2 and D5 and the diff stat of the review range.
