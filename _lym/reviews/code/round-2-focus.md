---
round: 2
focus:
  - "internal/landingshed/finalize_gate_test.go (the narrowing table) and internal/landingshed/verifygate.go (newVerifyGate, the treePasses seam over verifytree.HeadTree and verifytree.PassesOnTree): do the tests satisfy PATTERN-test-stand-ins, is the real wiring driven, and is a failed --diff gate followed by a fixer change covered?"
  - "internal/landingshed/finalize.go (gateAndFix, gateCall) with gateKeyRefusal in internal/gatecli/run.go: what happens when the landing key's scope in gate.yaml is not all, and does any route add --diff where the tree should be gated whole?"
  - "internal/landingshed/verifygate.go (passedByAnotherCall): which recorded commands count as another call's pass, including gateslot.FailedTestsCall and lym gate red-first calls, and does that match what the doc comment states?"
  - "internal/gatecli/detachfront.go (testRequest.words, cappedCall): does a capped lym gate test --gate <key> --diff call reach the detached runner with every flag, with its own key directory and the same refusals as an uncapped call?"
  - "The text describing the narrowing (the gateAndFix comment in internal/landingshed/finalize.go, internal/gatecli/doc.go, the Long help in internal/gatecli/cli.go, pattern/PATTERN-gate-slot.md, pattern/PATTERN-test-speed.md, _lym/landing/summary.md): does each state the condition the code checks and no stronger guarantee, and do the whole-repository guards such as cmd/lym/crosscompile_test.go run where the text says they do?"
  - "docs/research/speed/gate-slot-count-2026-11-30/report.md and _lym/landing/summary.md: does every claim about waiting and about the hub's gate.slots value agree with the report's tables and the current setting, and can each table be reproduced from the study directory?"
---
