# Full autonomy stops too often: concrete rules for what full settles

`full-autonomy-real-rules` · Task · sketch, arbiter, loom, orch, heddle · starting · Worktree-Create

Decision record: [Sketch](decision-full-autonomy-real-rules.md)

## Seen (operator, 2026-12-05: "full auto is not full auto today")

The event record for 2026-12-03 to 2026-12-05 shows most stops at `full` are review rounds at Code-Bouncer.
The arbiter settles some rounds and resumes the run itself, as for `gocache-trim-auto` and `card-gate-tier0-only` on 2026-12-05.
For others it rules the round and then hands the stop on, and the orch must still run `circling accept` or `continue` and `lym loom resume`.
Until the hand-on, the circling verbs refuse the orch, so the run waits on two sessions in turn.
`lym report digest --since 48h` lists ten such hand-backs, among them `fabric-slug-and-broad-tests`, `gatecli-farm-shared-toolchain` (twice), `finalize-tiers-off-farm` and `area-abi9-proof`.
The other stops are a blocked writer row (`farm-dotnet-warm-tree`, Darn-Write, class unnamed) and a landing halt at Finalize (`landing-lock-rerun-waste`).
The settlement table in `.lym/orch/role-autonomy.md` also leaves rows to the operator at `full`, or holds them:
an accept over an open BLOCKING finding or a red gate, a cancel, a project or profile `wide`, a queue move and a hub-wide config key.

## Idea

Concrete rules for `full`, to be settled with the operator in this note's Discussion:

0. The orch never asks the operator about a call the table gives it at `full`, such as moving a note out of a project to release it alone.
   It takes the call and reports it afterwards. On 2026-12-05 the orch asked about `landlock-trial-binaries` instead; the operator called that the weakness of `full`.

1. The arbiter takes every round it rules at `full`, as it already does for some: it runs the circling verb and the resume itself.
   It hands the stop on only when the table holds it or it finds no ruling; first find from the verdicts what made it hand on the others.
2. At a review's hard cap with an open BLOCKING finding, `full` raises the cap by one round once, then makes the stop a severe halt, instead of holding it at once.
3. A writer row blocked with class unnamed gets one fresh-agent retry from lym before it reaches the orch.
4. A landing halt at Finalize is retried by lym once the parent lock frees, before it reaches the orch.
5. At `full`, a run whose entry landed work has overtaken is held and reported, as today; every other operator-only row stays the operator's.
6. A stop the orch takes longer than `beam.halt_chase_min` to settle is measured in `lym report convergence`, so the operator sees where `full` still stops.
