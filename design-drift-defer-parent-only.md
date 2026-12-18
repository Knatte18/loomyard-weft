# Let the listing hub orch run lym drift defer on a sandbox hub

`drift-defer-parent-only` · Task · enhancement, drift · starting · Worktree-Create

Depends on: [`autonomy-two-levels`](design-autonomy-two-levels.md)

## Seen

Found in `docs/research/area-trial-sandboxes-round-3.md`: the writer and the loomyard orch were both refused `lym drift defer`,
so the step waited on a mail chain.
Since f42e5fb54, `drift defer` admits a run session of a hub that lists the run's hub in `creel.sandbox_hubs`,
and `lym sandbox` carries it on the host.
Since ee6c43ed7, a tented run session reaches `lym sandbox` through the strand broker.
The orch of the listing hub is still refused: the permit covers run sessions only, and the broker refuses an orch and a strand of the prime.

## Operator decision (2026-12-17)

The orch of a hub that lists a sandbox hub in `creel.sandbox_hubs` may run `lym drift defer` on that sandbox hub.

## What to build

Admit the orch role of the listing hub, `orch` and a numbered orch role, to the sandbox permit for `drift defer`, on the host and through the strand broker.
Every other strand of the prime stays refused, and the permit reaches no hub the listing hub does not list.
