# Finalize blocks on an uncommitted edit a review agent left, and no role of the run may commit or drop it

`finalize-uncommitted-leftover` · Task · bug, landing, shed, burler

Depends on: [`full-landing-rerun`](design-full-landing-rerun.md)

## Seen (gate-target-list-read-cost, 2026-12-05)

After the arbiter settled Code-Review round 1, Finalize blocked: `internal/gatecli/doc.go` held one uncommitted line on top of the fixer's commit `27dd384e8`.
The tackler handed it back, since its role runs no git command that changes anything; the orch may not edit or commit in a task pair either.
The only route left was asking the shed driver to commit it.

## Idea

The row that made the edit commits it before it ends, enforced by its gate, or Finalize commits a leftover edit of the run's own agents as a fix commit and names it in the change description, instead of blocking.