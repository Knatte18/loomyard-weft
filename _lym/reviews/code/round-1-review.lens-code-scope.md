```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Map each change in the diff to the decision that asks for it.

**Decisions** (from the decision record alone: the goal points under `## Goal`, plus every `Added after Discussion` entry)
- G1, first goal point: "Before the same-head rerun, rerun only the failed tests, not the whole verify; free the lock for the fixer at once when they fail again." Changes C1 and C2 build it. The parent's added entry A1 points this goal at the bisection.
- G2, second goal point: run the repository-wide pattern tests in a run's own gate. Entries A2 and A3 narrow it to a hub setting the orch writes. A2 also keeps the `//lym:only` markers of `cmd/lym` unchanged. The diff has no change for G2, and per those entries none belongs in it.
- A1, "Bisection probes each prefix with the chain's failed tests first". Changes C1 and C2 build it.
- A2, "The tiers lint runs in darn task gates". A3 narrows it to the hub's own setting. It needs no code change, and the diff has none.
- A3, "No tiers-lint default in the template". Respected: the diff stat lists no `internal/gateslot/template.yaml` and no `cmd/lym` file.

**Changes**
- C1, the bisection probe. `finalize_batch.go:284,326-328,401-472` covers the probe parameter of `gateChainCommit`, `bisectBatch` deriving the probe, and the run that repeats the failure and skips the whole gate. `verifygate.go:465-497` adds `failedTestsProbe` and `repeatsFailure`, and `verifygate.go:448-463` extracts `failedTestsRun`. Traces to A1 and G1.
- C2, the same-head rerun drops its whole-verify fallback. This covers `rerunTestFailure` at `verifygate.go:401-446`, the removal of the `dropPass` seam and its wiring at `verifygate.go:149-164,193-196`, and the `command` parameter dropped from the call at `verifygate.go:389`. Traces to A1, its second sentence. Removing `dropPass` is forced, since no whole-call rerun is left to record a pass.
- C3, the docs: `internal/landingshed/doc.go` (bisection lines and rerun lines) and the bisection bullet in `pattern/PATTERN-landing.md:32`. Forced by C1 and C2, which made both texts stale.
- C4, the tests in `verifygate_test.go`. It drops the `wantDropped` rows, switches the rerun rows to the Go failure, and adds `failureReport`, `TestFailedTestsProbe_RunsOnlyNamedGoTests` and `TestVerifyGate_RepeatsFailure`. Forced by C1 and C2.
- C5, `finalize_gate_test.go:107-137`: the flaky landing-text tests now take a Go failure. Forced by C2, because a failure that is not Go no longer reruns, so these tests could no longer reach their flaky path with the old fixture.

**Findings:** none. Every change traces to A1 or G1, or is forced by a change that does. G2, A2 and A3 call for the orch's hub setting and an unchanged template, and the diff stays out of both.

Tool calls: none. Every source I needed was already in the inherited context: the decision record, both diff pieces, and the `git diff --stat` output. I created no throwaway repository.
