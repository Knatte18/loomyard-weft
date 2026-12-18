# State the calls on a run once, in a spec lym loom call-rules prints

Several agent texts each stated the rules for the calls made on a running task, and the copies disagreed.
The review escalation brief let its reader settle a question only on a recorded operator decision,
while the orch role has the run's parent settle every run-level call itself.
The orch's main file filed a repeating stop's bug with `lym selfreport create`, while `role-findings.md`
puts lym's own bugs on the board when the hub works on LoomYard.
This change acts on jobs 14 to 17 of `docs/research/one-instruction-per-job.md`, the orch's side of its job 3,
and rows 8 and 9 of its first table.

| Rule | Its one text |
| --- | --- |
| What each review escalation cause means | new spec `contracts/specs/loom-run-calls-spec.md` |
| Who settles a run-level call, and what counts as a recorded operator decision | the same spec |
| Recording a call, folding added entries, and what a closed scope takes | the same spec |
| What the run's parent and the arbiter each do at each cause | the same spec, one section each |
| Answering a review, code-review or drift-judge request | `contracts/orchrole/role-review-request.md`, replacing three files |
| Where the orch files a lym bug | `role-findings.md`, which the orch role and the autonomy run notice now point at |

Behaviour that changes:

- New verb `lym loom call-rules` prints the hub's copy of the run-calls spec from any worktree, arming no run.
- The escalation brief keeps the round's facts and materials, and tells its reader to settle by the parent's section of the spec.
  Its reader now settles every call itself, following a recorded operator decision where one answers it.
  The decide steps no longer say "on the ground of the operator decision you applied".
- The arbiter's prompt reads the spec, and its rule per cause moves to the spec's arbiter section.
  The paragraph listing the parts of the brief that did not bind it goes, since the brief no longer holds the parent's procedure.
- The run-parent block of the parent directive shrinks to one line naming the verb.
- `role-run-calls.md` keeps only what the orch does besides: the arbiter's own hand-on, faults, bounce budgets, peers,
  questions, fixing a run and recording an operator decision.
- The orch role points to `role-review-request.md` while any of the three review requests can reach the orch.
  The render deletes a copy of the three old files left beside the role.
- The texts that restated the way forward of `lym selfreport create`'s refusal inside a tent drop it,
  since the refusal names it.
- The tmux-tier rule for the orch now stands in the spec, and the autonomy run-post instruction points at the verb.
- The phrase table in `contracts/stencils/jobtexts_test.go` gains three rows owned by the spec,
  and the repeated-line list loses the entry for the two merged review-request files.

## Design decisions

- The spec is named `loom-run-calls-spec`, not the study's `run-calls-spec`,
  so it deploys under the `loom` family beside the verb's other specs.
- The arbiter's rules per cause move to the spec, at the cost of one read for the arbiter,
  so every reader of a cause's meaning and its handling reads one text.
- The tmux-tier rule keeps two copies, `loom-fragment-run-limits` for spawned sessions and the spec for the orch,
  as the study's decision 1 recommends.
- The three review-request mails keep their own render conditions; one pointer line names the shared file when any is on.

## To check by hand

- Read `contracts/specs/loom-run-calls-spec.md` against the brief `contracts/stencils/bouncer/bouncer-template-escalation.md`:
  a one-shot fork reading the brief must find the parent's procedure only in the spec.
- `contracts/stencils/loom/loom-template-arbiter.md`: check that the pointers to `## Your rulings`, the extra round and
  `## Budget facts` are enough for the arbiter to apply the spec's arbiter section.

## Merge danger

**Door:** two-way
**Blast radius:** stencils
