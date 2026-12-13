---
round: 2
focus:
  - "internal/dobbyengine/piecer.go, parsePiecerVerdict's line-by-line fallback: how does it read a verdict or verb value that carries YAML syntax (quotes, a trailing comment, a block-scalar indicator) beside a why holding an unquoted colon and space, and does any such format slip still hand the stop to the orch, which the decision record rules out?"
  - "internal/dobbyengine/piecer.go, parsePiecerVerdict's fallback: what happens to an already set field when a later line, such as a wrapped why, opens with verdict:, verb:, why: or question:?"
  - "internal/dobbyengine/piecer_test.go: do the rows for the verdict reader pin the behaviour the fallback in parsePiecerVerdict has for those values and continuation lines?"
  - "The spawnWaits doc comment in internal/battenshed/innerrun_spawnconfirm.go and the respawn-cap sentences in internal/battenshed/doc.go: do their claims about the wait reason naming the park match what internal/battenshed/innerrun.go does once the respawn cap is spent?"
  - "The parked refusal (ErrChildParked, kind parked): do the Call doc comment in internal/battenshed/innerrun.go, the Spawn field doc in internal/battenshed/deps.go, the Long help of start in internal/loomcli/start.go and of resume in internal/loomcli/resume.go, and the refusal-kind text in docs/overview.md agree with the code?"
  - "_lym/landing/summary.md, Merge danger section: does the stated blast radius cover what the diff can break, including the dobby's reading of piecer verdicts and the refusal envelope of lym loom start and resume?"
---
