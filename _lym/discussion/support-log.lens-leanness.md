```yaml
lens: leanness
outcome: reported
```

Lens: leanness. I reviewed the decision record for content to move or cut, and noted anything else in passing.

**Findings**

1. MEDIUM, D6 Rationale and D9 Evidence. The 725 s mirrored-networking figure and the `%Temp%\wsl-crashes` detail are narrative from the research docs. The plan writer needs only the rule. Keep "refuse when a closed-port connect is not refused within 1 s" and the citation of `docs/research/gate/septim-gate-measure.md`, and cut the figure. Evidence: D6's Rationale restates the measurement doc's numbers. The doc is cited and holds them.

2. MEDIUM, D7 Rationale. "sending the tree took 1.5 s (...), so no rsync state is kept" argues against an alternative that was not chosen. That argument already sits in the support log under Rejected alternatives ("rsync deltas into a kept per-worktree directory"). The compaction rule says Decisions carries Decision and Rationale only, with rejected alternatives in the support log. Cut the rsync clause from D7.

3. LOW, D4 last line. "No TLS is used" is a not-chosen alternative stated in the record, and the support log already rejects TLS. It could be reworded as a positive bound, "the stream is unencrypted", which carries a fact the plan writer needs. Keep that fact and drop the framing as a choice against TLS.

4. LOW, D8 Rationale. "the study puts child cleanup, guards and the stray check on Septim" repeats the Decision's own list. Cut it and keep only the guard-drift reason.

5. LOW, Notes for the plan writer. All three bullets name code locations (`runInvocations`, `boardserve/run.go`, `creelengine/server.go`, `detachfront.go`). That is the job of `relevant.md`, which the spec says carries the code head start ("The list of code the writer read belongs here, never in the decision record"). Move them to `relevant.md` as entries, since `tierrun.go`, `counters.go`, `boardserve/run.go`, `creelengine/server.go` and `detachfront.go` are missing from it. Then drop the section or keep only a design hint.

6. LOW, Constraints, last bullet. The `PATTERN-gate-slot` "holds unchanged" line is the same claim as D11's Rationale. State it once, in Constraints, and cut the echo.

7. LOW, Auto-mode assumptions. The first two bullets repeat D5 (slots in `--slots`) and D4 (no encryption) as stated. Those are decisions, not assumptions. Keep only the true assumptions: the WSL kernel allowing namespaces, and the machine name.

8. LOW, Goal. The last sentence, "a farm that is down, mismatched or lost costs at most one local rerun", is a bound that D14 states. That is acceptable for emphasis, so no change is required.

9. LOW, the support log's Interview Turn 2. It lists findings that were also put into the record, which is fine there. No relocation is needed: the completeness test passes, because every requirement-bearing finding (no host field, no tracked-plus-untracked helper) has a home in D7 and D15.

Outside my lens, noted only: D12's "from `gate status` data locally" is vague, since `gate status` shows no waiters. The wait records (`gateslot/wait.go`) are the likely local queue source. This is for the walkthrough or bound-breaker lens.

Further tool calls: none.
