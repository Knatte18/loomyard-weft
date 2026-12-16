```yaml
lens: code-correctness
outcome: reported
```

I checked every function, branch and error path the diff adds or changes, running each with a concrete input. I found one LOW finding and nothing else.

**Branches run:**

- **`runBeamSteps`, prime, `noOrch=false`, `BeamUp` succeeds:** the `else if` is skipped and `PrimeBeamWayForward` stays "". This is correct, because `beamUp` with `SkipOrch=false` either starts the orch or returns the error from `startOrch` (start.go:572-577).
- **`runBeamSteps`, prime, `BeamUp` fails:** only the warning is set and `OrchLive` is not called. Correct.
- **`runBeamSteps`, prime, `noOrch=true`, `BeamUp` succeeds:** it calls `downOrchWayForward(deps, PrimeName, "root")`. `OrchLive` resolves `WorktreePath(prime, PrimeName)`, the same path `BeamUp` resolves for the prime (deps.go:136). Correct.
- **`runBeamSteps`, beam, `noOrch=true`, refused by `beamUpRefusal`:** the error becomes a warning naming `lym beam start`, and no way forward is set. Correct.
- **`runBeamSteps`, beam, `LandingHeld` read fails:** it continues with the warning that already names `beam start`. Correct.
- **`downOrchWayForward`:**
  - `OrchLive` returns an error: the line names the cause and the command. Correct.
  - Returns `(false, nil)`: the "its orch is down" line. Correct.
  - Returns `(true, nil)`: "". Correct.
- **`heldBeamWayForward`, own-landing hold:** the new clause says `lym beam start <slug>` starts the orch alone. `beamUpRefusal` refuses only when `held && !ownLanding` (refusal.go:72). With `ownLanding` set, `beamUp` skips the dobby and still starts the orch (start.go:551-577). `LandingHeld` reads the beam's own pawl run, so the claim holds. Correct.
- **`adoptFields`, `PrimeBeamWayForward` "" or set:** the key is left out or emitted. Correct.
- **`hubDepsAs.OrchLive`:** a `ResolveWorktree` error is returned and reaches the read-error line. Correct.
- **`createSteps` → `orchNextStep`:**
  - `RootDriven` (new entry with `!entry.Beam`, or one marked root-driven): returns the adopt-then-start clause and makes no reads. Correct.
  - Self-driven, run started fresh (`RunLive` false): "". Correct, since the first pass's Beam-Up starts the orch.
  - Self-driven, run live, pair absent: "". Correct.
  - Self-driven, run live, pair present, origin not marked as a beam: `beamOrchDown` returns `(false, nil)`, so "". Correct.
  - Self-driven, run live, pair present, origin marked, orch not live: the "down" line. Correct.
  - Self-driven, run live, pair present, read fails: the read-error line. This is correct on its own, but see the finding below.
- **`beamOrchDown`:**
  - `ResolveWorktree` error: wrapped and returned. Correct.
  - `ReadOrigin` error: wrapped and returned. Correct.
  - Origin not found: `(false, nil)`. Correct.
  - `OrchLive` error: wrapped and returned. Correct.
- **Fakes:** the `world.BeamUp` fake marks the orch live only when `noOrch` is false and `BeamUp` did not fail. The `createWorld` `OrchDown` fake returns the error it is given. Both are consistent with the real code.

**Finding:**

- **LOW, design, `internal/beamcli/create.go` `orchNextStep`, the `err != nil` branch.** While the run's Worktree-Create is still making the pair, `PairPresent` can be true before the pair resolves or its origin record reads. `beamOrchDown` then returns an error, and the create names `lym beam start <slug>` for a pair that is not yet marked as a beam. That contradicts the stated rule that a pair not yet marked gets no such line. Running the command then would refuse or start nothing useful, because the run's Beam-Up still starts the orch. The fix is to word this branch without the instruction while the origin record is unread, or to treat a failed resolve or origin read like "not marked". Evidence: create.go:442-448 in the diff, `beamOrchDown` at orchview.go:594-601, and `PairPresent` as `pairWorktreePresent` at beamcli/deps.go:66.

**Tool calls:**

1. adoptcli/deps.go:125-145, `fabricengine.WorktreePath` and `orchroute.Live`: to confirm the prime resolves the same way in `OrchLive` and `BeamUp`, and what a liveness read can fail on. My context had only the diff hunk.
2. `orchcli.beamUpRefusal` and beamcli `PairPresent`: to confirm `beam start` over an own-landing hold starts the orch, and what `PairPresent` checks. Neither was in my context.

I created no throwaway repository.
