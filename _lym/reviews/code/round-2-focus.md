---
round: 2
focus:
  - "internal/shuttleengine/open.go Runner.Open and internal/lymtemp/session.go SessionDir: settle whether every owner passed to lymtemp.SessionDir exists on disk before the session's temp directory is named, including an opened Codex session's directory, so that no sweep started by another lym process can remove a live session's TMPDIR."
  - "internal/lymtemp/sweep.go Root.Sweep and sessionOwnerGone: settle whether a dry run lists exactly the candidates the applied sweep removes, including a session directory whose owner is a run directory judged dead in the same pass."
  - "internal/lymtemp/session.go writeSessionOwner and the sweep's handling of owner files: settle whether a differing existing owner file is detected, and whether an owner file left without its session directory is ever removed."
  - "pattern/PATTERN-lym-files.md, internal/lymtemp/doc.go, internal/lymtemp/run.go, internal/cleanupcli/doc.go, docs/overview.md and _lym/landing/summary.md: settle whether each description of the sweep and of the change's door and blast radius matches what the changed sweep does."
---

Targets the round after round 1; entries restate their own sites.
