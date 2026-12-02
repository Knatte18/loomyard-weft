---
round: 2
focus:
  - "internal/shuttleengine/wait.go finalize hook (the block that sets Result.DeathCause and Result.APIError when outcome == OutcomeDied and the run was not stopped): settle whether a test drives a died run after an API-error stall and asserts both fields on the Result Wait returns, and whether that test would fail with the hook removed or its guard inverted."
  - "internal/shuttlecli/run.go, the block that prints apiError when Result.APIError is non-empty: settle whether a died run's output also carries deathCause, and whether _lym/landing/summary.md describes this reader accurately."
  - "_lym/landing/summary.md ## Merge danger: settle whether the Door and Blast radius lines each hold one allowed word and whether the blast radius covers what the diff to shuttleengine finalize, the Result and the run-finished log line can break."
---

Each entry restates the site it depends on and asks a question; none presumes the answer.
