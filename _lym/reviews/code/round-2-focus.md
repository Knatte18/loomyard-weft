---
round: 2
focus:
  - "internal/gatecli/ratchet.go (overruns) and the baseline record in internal/gateslot/baseline.go: which tier runs write a baseline, and which tier runs find one to be judged against? Settle it for the tiers that card, batch, webster, darn-write and code-burler-fix gates run, not only the finalize tiers."
  - "internal/gatecli/ratchet.go (checkCosts): can a run that left tests out (a farm or missing-tool skip, or a gate-added -skip) or a run whose words after -- change its cost (-count, -race, -short, -cpu, -cover) lower a baseline or raise a finding?"
  - "internal/gateslot/baseline.go (RecordMeasurements, RaiseBaselines): at what point does a lowering or a stated rise take effect relative to the finalize call passing and the task landing, what happens with two tasks' rises on one package, and does anything keep who raised a baseline and why?"
  - "internal/testkit/costkit: for each measure (git calls, processes, sleep seconds, CPU seconds), can an unchanged package fail by chance or by host state, or record a false zero? Look at the sleep sampler, builds a test waits for, an inherited GIT_TRACE2_EVENT and a trace socket that does not open."
  - "cmd/testtiming/census.go against costkit's Start: does the git census still count git processes for packages whose tests run through tmuxkit.Main?"
  - "Text that describes a cost finding or the ratchet (internal/verifytree/verify.go BudgetStop and BudgetAdvice, the lym gate report help in internal/gatecli/report.go, internal/gatecli/doc.go, pattern/PATTERN-test-speed.md, pattern/PATTERN-test-isolation.md): does it match what the code does, including the raise verb and every key the report prints?"
---

The entries follow the areas the diff touches and state no expected outcome.
