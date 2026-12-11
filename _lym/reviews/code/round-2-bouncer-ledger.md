---
round: 2
ledger:
  - key: configreg-test-pins-old-shuttle-localdenied
    rounds: [1]
    status: resolved
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: refused-shuttle-config-runs-unconfined
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
---
`configreg-test-pins-old-shuttle-localdenied`: raised in round 1 as BLOCKING, reported resolved in round 2.
The shuttle entry of `wantLocalDenied` now lists `tenting`.

`refused-shuttle-config-runs-unconfined`: open in rounds 1 and 2, with the code unchanged between them.
`gateConfinement` and `operatorLaunchInTenter` warn and run unconfined on any shuttle load error, so a refused worktree `shuttle.yaml` still turns tenting off for gate calls and `lym claude`.
Its class moved from `decision` to `design` with the round 2 review.
The review reports that the decision record's rulings disagree on it: `arbiter-r1-eafa86` asks for fail-closed code, and the later `parent-f7db6a` puts that out of this run with no code change.
The run's parent decides which ruling holds.
The other route is to narrow the claim in the research documents.

Round 2 also reports no defect on the denied-key pins or on YAML merge keys against `ValidateWorktree`.
