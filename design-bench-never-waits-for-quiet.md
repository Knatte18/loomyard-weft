# A bench never waits for a quiet machine

`bench-never-waits-for-quiet` · Task · enhancement, heddle · starting · Worktree-Create

## Seen

A bench task's body capped its calls to run only "when the hub runs at most two other runs".
On a busy hub that never happens, so the run stood still waiting for a quiet machine.
Other runs have stalled the same way on waits for a quiet machine.

## Change

Add one rule to the "Benches and measurements" section of `internal/heddleengine/board-policy.md`:

- A bench, trial or measurement never waits for a quiet machine, a load threshold or a count of other runs:
  its calls run at once, and its report states the load during each call, such as the other runs going and the load average.

Operator decision 2026-12-18: never wait for a quiet machine.
