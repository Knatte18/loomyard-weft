---
round: 3
focus:
  - "internal/areacli/session.go and internal/areacli/geometry.go: does package areacli name the TMUX_TMPDIR variable by exactly one constant, with every use in sessionPlaces going through it and the refusal still saying the area root is unknown?"
  - "internal/areaengine/session.go (SessionPlaces.TempDir, SessionRuleset) and internal/areacli/session.go (sessionPlaces): is a narrowed session's temp directory its own, or shared through os.TempDir() from the supervisor's run directory? Whichever the diff chose, do the doc comments, both doc.go paragraphs, the session verb's Long text and docs/overview.md describe that choice truthfully?"
  - "docs/overview.md area paragraph, internal/shuttleengine/areasession.go and internal/reedengine/lock.go (revivalCmd): a strand whose lines were stored before the area was on, or by a binary without the session verb, is replayed as stored. Does the diff either document that it resumes with the area's whole domain, or wrap at revival?"
  - "internal/areaengine/session.go#NarrowsToPair and the docs/overview.md sentence listing the roles that keep the area's domain: does each prime role that keeps the hub's domain have a stated reason that holds for that role, checked against the role's stencil for a verb that starts a strand?"
  - "internal/areaengine/session.go#SessionRuleset and SessionPlaces.Bolt: the Bolt checkout is granted with write. Does the diff either narrow the write grant to the subpaths a task session's verbs write, or state in SessionPlaces.Bolt's doc and docs/overview.md that a narrowed session can rewrite the config, specs, stencils and board that hub-wide sessions read from it?"
---

Each entry names a place and the question to settle; none caps severity or pre-states a verdict.
