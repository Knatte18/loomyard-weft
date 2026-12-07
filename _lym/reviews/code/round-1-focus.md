---
round: 1
focus:
  - "internal/shellguard/readonly.go: does the read-only guard refuse every board, config and run verb, every git write and every shell write other than the verdict file, including wrapped, chained, path-qualified and flag-prefixed forms, while still allowing the reads the answerer stencil asks for?"
  - "claudeengine/readonly.go, codexengine/guards.go and the settings and manifest changes: can the answerer edit or write outside its verdict file through any tool (including subagents, notebooks, MCP) under either provider, and do the manifests stay consistent with PATTERN-engine-parity?"
  - "internal/autonomyengine/answerer.go with mailbox.go, relay.go and forward.go: trace one question through start, verdict, deadline and settle, including module restart, start failure, malformed or missing verdict and failed post. Can a question be lost, answered twice, left unsettled or start a second answerer?"
  - "Level changes: is answerer-start asked through stopclass.Decide at the level read when the verdict settles, is an unread level handled, and does a drop to off drain every mailbox item to the orch?"
  - "The relayed answer and hand-on stencils: is the answer quoted as data so its text cannot escape the quoting or exceed one creel delivery, and does the answerer stencil name every hand-on case the Goal and record give?"
  - "beam.answerer and beam.answerer_timeout_min: are they per-worktree keys read through dobbyengine's lookup from the asking run's worktree, with defaults, validation and key naming that match the sibling keys?"
  - "contracts/orchrole and the triage and autonomy-kind stencils: compare each rule in the removed role files and role-triage.md against its new home. Is any rule dropped or weakened without the Goal asking, and does any pointer to a removed file remain, in beamcli help text, landingshed, orchengine or docs?"
  - "RenderRoleFile, orchengine state and watcher, and resume or reload paths: are stale role files deleted, is the level line gone everywhere, and does removed state leave older records still readable?"
  - "docs/overview.md, both glossaries, pattern/ and _lym/landing/summary.md: do the declared PATTERN changes and D13 lines land, do the claims match the code, and is the merge-danger call right?"
  - "Tests that exist at the review base (stopclass, orchengine, watcher, module_test, seam allowlist): was any assertion loosened or removed without a Loosened-Check trailer, and do the Root-Cause trailers match what the diff fixes?"
---

Seeded from the decision record's Goal and the commit stat of the review range.
There is no plan directory, so the review measures against the amended board entry alone.
