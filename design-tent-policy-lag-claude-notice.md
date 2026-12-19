# Tell the orch when a hub's approved tent policy lags lym's, and quiet the missing .claude grant

`tent-policy-lag-claude-notice` · Task · enhancement · running · Code-Burler-Review

Depends on: [`tent-policy-agent-cache`](design-tent-policy-agent-cache.md)

## Findings

From `docs/research/trial-step3-rer-c9a015-decisions.md`, section "Findings that ask for a decision":

- A tented start reads the hub's approved `_bolt/_tenter/grants.yaml`, not the shipped `internal/tenting/agentpolicy/grants.yaml`.
  The `local_tcp: allow` fix landed and deployed, yet `cs` kept `deny` until the orch edited the file and the operator approved it.
- Every tented gate call in a worktree without `.claude` prints
  `the read-only path worktree-claude names <worktree>/.claude, which matches no existing path; it is skipped, and nothing keeps it read-only`.

## Change

- Decided: the hub's orch, not the operator, is told which approved files lag the shipped policy,
  since the orch writes the policy and the operator only approves it.
  Name the lag through an existing orch notice path (for example the reconcile or tidy pass), naming the file and the keys that differ;
  never edit an approved file.
- Stop the repeated notice for an absent `.claude`, the narrower way the code allows:
  a grant on a path that may be absent is not warned about, or the notice is given once per worktree.
  If it needs a tenter change, ask `ten:orch` through the orch and record the wait.
- Prove both with rows in the existing tests of `internal/tenting`.

## Not changed

The sandbox hubs `cs`, `sbone` and `lyt` stay tented: they are where tenting is tried.
