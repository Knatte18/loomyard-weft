```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the board entry's goal points.

**Decisions** (the `## Goal` entry; the record has no `Added after Discussion` entries)
- **D1:** a task landing whose change touches only `.go` files keeps the narrowed tier0.
- **D2:** a task landing whose change touches any other file outside `docs/` runs tier0 whole.
- **D3:** a beam landing on its parent always runs tier0 whole.
- **D4 (open):** whether the narrowed scope already takes in tests that build and run the `lym` binary.
- **D5 (open):** whether the rules belong in `Finalize`'s scope choice alone or also in the queue's batch gate.

**Changes → decisions**
- **C1:** `gateslot.Config.NarrowingTrusted`, its `scoperSources` table and `TestConfig_NarrowingTrusted` (`internal/gateslot/config.go:180-215`, `config_test.go`). Traces to D1 and D2.
- **C2:** `Finalize.changeTrustsNarrowing`, its `gateAndFix` guards on both switch branches, and `TestFinalize_ChangeTrustsNarrowing` (`internal/landingshed/finalize.go:1357,1361,1391-1424`). Traces to D1, D2 and D3. It covers both the `--diff` narrowing (unmoved parent) and the `--tier0-base` narrowing (moved parent); the entry's Seen names both commits.
- **C3:** the `Deps.GateNarrowingTrusted` seam, `gateNarrowingTrustedLookup`, the `verifySource` field, the wiring in `planVerifySource`, `darnVerifySource` and `landingDeps`, the `intentionallyNil` rows in battencli and loomcli, and the `landingdeps_verify_test` assertion. Forced by C2.
- **C4:** the rows and trust lookup in `verifygate_integration_test.go`, renamed to `gateLookupsOver`. Forced by C2, since the existing rows now need a merge base and a changed set to keep narrowing.
- **C5:** the `landingshed` doc.go prose, including the reword to "another package's source files", the `gateAndFix` doc comment, and `pattern/PATTERN-gate-slot.md`. Forced: these documents describe the narrowing, and C2 changed it.
- **C6:** the follow-up comment-wrap commits `e1237e9f4` and `e897336aa`. Forced by the comment lint on C5's prose.
- No change is unrequested scope.

**Decisions → changes**
- **D1:** C1 and C2.
- **D2:** C1 and C2.
- **D3:** C2. The `PullRequest.BeamRecord` seam is wired only for pawl runs (`internal/loomcli/landingdeps.go:93-94`), and the code comment there says only a pawl run lands a beam.
- **D4:** no code change. The change description settles it as needing none. `internal/impactset` already adds every package whose tests import `internal/testkit/lymbin` when `cmd/lym` is reached (`internal/impactset/graph.go:111`, `internal/impactset/doc.go:25`), and the loomcli smoke tests that use the binary sit in tier1 or tier2. Settled without scope loss.
- **D5:** no code change. The change description settles it as "Finalize alone". The batch gate is built by `newBatchGate` (`internal/landingshed/finalize_batch.go`, `verifygate.go:188`) and never sets `overDiff` or `tier0Base`, so the batch gate never narrows. Settled.

**Findings**

1. **LOW, scope.** `internal/gateslot/config.go:39` (diff piece 002, line 39; `scoperSources` `fixtureDir: "testdata"` at config.go:193). A `.go` file under a `testdata` directory counts as untrusted, so a change of only `.go` files can run tier0 whole. D1 says a landing that touches only `.go` files keeps the narrowed tier0, so this is stricter than the entry's literal rule. It does serve the entry's stated motive (Seen: tests that read testdata are missed), and the change description states it as a design decision. The record holds no ruling on it, though.
   - Evidence: `_lym/discussion/decision-record.md:16`, `_lym/landing/summary.md:26-27`.
   - Fix: get the parent to confirm the testdata exclusion as part of D1, or drop the `fixtureDir` check so every `.go` file is trusted.

No throwaway repositories were created.

Tool calls:
1. Grepped `internal/impactset` for its `lymbin` handling, the tiers of the loomcli smoke tests, and the `newBatchGate` body. My context had not shown how impactset treats binary-building tests or whether the batch gate sets a narrowing flag, and D4 and D5 needed both.
