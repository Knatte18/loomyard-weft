---
round: 1
focus:
  - "Loaded-skill check: trace Spec.Skills from runCmd in internal/shuttlecli/run.go through the Runner's run path, and settle whether a shuttle run gets the same check the record asks for (the one lym makes for its own roles), including for a skill name that does not exist and an engine that cannot load skills."
  - "New header lines in internal/shuttlecli/cli.go: check each statement (retry then skip with a warning, refusal on an engine that cannot load skills, the api-error died outcome, the hidden-anchor refusal) against the code that implements it."
  - "Long help of shuttle run in internal/shuttlecli/run.go: text was removed to stay under a byte cap; settle whether a caller of the command still learns what it needs from the help, or whether the removed facts were only of use there."
  - "Session scope outcome: with claude.session_scope on, check that --skill on a run leads resolveSessionScope in internal/shuttleengine/claudeengine/scope.go to enable the plugin, and that the claims in docs/overview.md and the Long help about this match the code."
  - "Scope: search for other places that describe or wrap lym shuttle run (skills, stencils, docs) and for other hand-start paths that build a Spec, and settle whether any should mention or pass --skill."
---

The round is a small change: one new flag, its test case, help and header text, and a docs paragraph.
The record came from the board entry without an interview, so its two Design bullets are the answer key.
