---
round: 1
focus:
  - "Where the repository's language comes from: the diff reads only the row gate.scoper names (internal/gateslot/launchguards.go, internal/shellguard/foreignscript.go), while the record says scoper or project rows. Settle what a session gets in a hub with more than one language, a scoper row with no script_interpreters, a scoper naming no row, and an absent gate config."
  - "Wiring through both engines: trace every launch path in claudeengine and codexengine and confirm each fills Language from LoadLaunchGuards and Interactive from the launch spec, including fork or subagent sessions, resume and manifest rendering."
  - "The foreign-script pattern and the existing python rows together: what a run session in a python hub and in a non-python hub is told and refused for python, including which steer it gets and whether the python config switch and the new row contradict each other."
  - "Agreement between the texts and the guard: compare the run-limits fragment, docs/languages.md, shellguard doc.go and the steer with the interpreters actually refused and the shapes foreignScriptPattern lets through."
  - "The fallback read in LoadLaunchGuards when the full gate config load fails: check that it keeps what LoadRefuseRaw did, and that a test still covers the fallback and the language it returns."
  - "The nilLegal entry added to internal/testkit/envkit/envkit.go: decide whether it loosens the seam walk, for instance by hiding a missed wiring of the language row."
  - "Changed test files outside the default tier, such as the integration tests in internal/shellguard and internal/orchcli, and cmd/lym/norecoverydeny_test.go: check whether they were run and still check what they say."
---

Seed pass over `git diff b2b39f6fcf5b8f289c7165ec5df464ad3f2bd2d7..HEAD` against the decision record.
The entries name places to look; none of them has been judged.
