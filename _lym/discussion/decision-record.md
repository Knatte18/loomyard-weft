## Goal

```markdown
## The gap

The shipped agent policy, `internal/tenting/agentpolicy/grants.yaml`, no longer grants a tented session any write on the code store's `objects`, `refs` or `logs`:
the session's code-store git goes through lym's git shim and the strand broker, and the host runs it on the session's own branch.

The records store keeps its write grants.
The policy still grants `[read, write]` on Bolt's common dir's `objects`, `refs` and `logs`
(the `bolt-git-objects`, `bolt-git-refs` and `bolt-git-logs` grants, under the `bolt_git_common_dir` placeholder).
So a tented session can still move, delete or forge any branch of the records store, Bolt's own included,
and make an existing object id read as content it chose, which git outside every tent then reads.

## Why it is a design of its own

lym's own verbs write the records store from inside a tent every day: `lym board`, `lym loom decision add` and the records commits of a run.
Closing these grants therefore means routing those verbs' records and board git writes through the broker to the host,
as the code store's writes now go, rather than a change to the policy alone.

## Change

Route a tented session's records and board git writes through the broker, run on the host,
then drop the `bolt-git-objects`, `bolt-git-refs` and `bolt-git-logs` grants from the shipped agent policy and tenter's matching test data,
and add those three directories to the paths the tent check probes for writing.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-15): Scope: records worktree own-branch commits only

Decision: This task adds the broker's records request and routes the records worktree's own-branch commits (CommitRecordsPaths, CommitAnchoredPaths and its trailers form, CommitEmptyWithTrailers, Fabric.Commit's weft commit) through it inside a tent. The agent policy's grants stay. Bolt board commits, Bolt and records pulls, and dropping the three grants with the tent check's write probes are follow-ups the orch files, not this run's work.

Rationale: The narrower reading of the record: the full routing spans about 45 callers and several sessions, more than one darn run; the grants can drop only once every records write goes through the broker.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - records-commit-handler-path-untested (class design, severity MEDIUM, open in rounds 1)
  - resolve-worktree-error-swallowed-in-own-records-commit (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
