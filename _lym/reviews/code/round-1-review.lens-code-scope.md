```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the decision that asks for it, and checked each decision against the changes that build it.

**Decisions**
- **G1 (board entry `## Goal`, Idea):** find the timing that `TestSmokeStatusStrandAcrossDriverSeeds` or its subtests depend on and make it deterministic. The added entry below narrows the cause to the test's shared state.
- **A1 (Added after Discussion, parent, 2026-12-04, "No test seam: the flake is the test's shared state"):** each scenario's lym subprocesses run with `loggedInAccountEnv`, which gives them a fresh logged-in HOME and their own XDG_STATE_HOME. Production code stays unchanged.

**Changes, each mapped to a decision**
- **C1:** the new `scenarioEnv` closure combines `skipWalkPush` with `loggedInAccountEnv(t)` (`smoke_drivingsurface_test.go:126-129`). It builds A1, and through A1, G1.
- **C2:** `requireNoStatusStrandAfter` takes an `env` parameter in place of `skipWalkPush` (`:131-133`). C1 forces this change, because the helper must pass on the scenario's env.
- **C3:** each of the four scenarios passes its env to every verb call:
  - "go driver" (`:152,155,159,172,199`)
  - "resume names…" (`:225,228,246`)
  - "start beside a runs strand", inline at `:292`
  - "llm driver" (`:348,351,355,375`)

  It builds A1 and G1. No `runLoomCLIWithEnvNoFatal` call in the file still passes the bare `skipWalkPush`.
- **C4:** three new doc-comment lines on the test (`:117-119`) state the isolation and its cause. C1 and C3 force them, since they document what changed.
- **C5:** commit `2ba7d190d` re-wraps that doc comment at sentence boundaries. C4 forces it.

**Decisions, each with the changes that build it**
- **G1:** C1, C2 and C3. A1 amends the goal from "timing" to "shared account state", and the record says A1 wins where the two differ.
- **A1:** C1, C2 and C3, across all four scenarios. The production-unchanged half also holds: the diff touches only `internal/loomcli/smoke_drivingsurface_test.go`.

**Findings:** none. Every change traces to A1 or G1, or is forced by a change that does. Every decision is built by at least one change.

**Tool calls:** none. I made no throwaway repositories.
