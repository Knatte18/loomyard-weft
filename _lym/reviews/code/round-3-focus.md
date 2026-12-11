---
round: 3
focus:
  - "A hub worktree `_lym/config/shuttle.yaml` holding `tenting: false` over a default layer holding `tenting: true`: follow the load error through `gateConfinement` (internal/gatecli/tenting.go) and `operatorLaunchInTenter` (internal/claudecli/machine.go). Settle whether the code, the preamble of docs/research/llm-code-run-unconfined.md and the matching docs/research/README.md entry agree on what such a worktree's gate calls and `lym claude` session do. The decision record's `## Rulings` section is reported to hold both `arbiter-r1-eafa86` and `parent-f7db6a` on this behaviour: settle which one is in force and measure the diff against it."
  - "If the diff now refuses on a `configengine.ErrInvalid` load error: check every caller of `resolveConfinement` (`gate test` in internal/gatecli/run.go and red-first in internal/gatecli/redfirst.go) and the operator launch path, whether other load errors and the no-tenter, not-in-hub and no-gate-config-directory cases still behave as before, whether the refusal names a way forward the user can carry out, and whether a test drives the refusal."
---
Both entries concern one behaviour: what runs confined when the worktree's shuttle config is refused.
