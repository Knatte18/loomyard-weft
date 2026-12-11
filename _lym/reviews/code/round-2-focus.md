---
round: 2
focus:
  - "internal/tenting/tenting.go, probeScript and its `beneath` walk: when `find` or `id` cannot run, or the walk otherwise fails, does the check refuse or does it pass the guarded directory, and do the probeScript doc and the refusal in internal/shuttleengine/tenter.go agree with that behaviour?"
  - "internal/tenting/probe_test.go, TestConfinement_CheckProbesWrites: would a test fail if the `-user \"$uid\"` branch of `beneath` that sends entries to `opens` were broken, is each such entry's mode asserted afterwards, and does any OS-bound row get generated on an OS it cannot run on?"
  - "docs/research/llm-code-run-unconfined.md, docs/research/README.md and _lym/landing/summary.md: does each quoted timing of the walk name the set-up it was measured in, is there a sign the timed script took the shipped walk's path, and do the claims about where the walk stops match the code?"
  - "The probeScript and Check doc comments in internal/tenting/tenting.go: does what they promise about restoring a changed mode hold when the check is killed at its timeout?"
---
