## Goal

```markdown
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
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - failed-lag-read-withholds-change-line (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
