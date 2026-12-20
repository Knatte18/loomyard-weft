---
round: 2
focus:
  - "Queue place of a halted leader: does a run that halts with HaltNoFailingRun keep its JoinedAt through the next lock holder's pruning and its own rejoin? Look at joinQueue in internal/landingshed/finalize_queue.go, Prune in internal/landingqueue/queue.go, the landingHalt calls in internal/landingshed/finalize_batch.go, and whether any new entry state breaks other readers of the queue record."
  - "Queue place of a run gating alone: when its landing gate or pre-verify fails with no failed run, does it keep its place and spend no fixer attempt? Look at runFixer, fixReview and the keepOutOfBatches calls in internal/landingshed/finalize.go and finalize_queue.go."
  - "Local fallback: can a Finalize landing gate or batch gate still run its tiers on this machine after the farm refuses? Look at internal/gatecli/farmattempt.go and farmchoice.go and at how the finalize gate call carries its host, including a hub with no farm peers, and check _lym/landing/summary.md against what the code does."
  - "Chain gate reruns: do they outlast a farm outage longer than a few back-to-back calls, and does a wait between them stop when the context ends? Look at the rerun loop in internal/landingshed/finalize_batch.go and its test."
  - "Solo landings while live runs wait: which paths still land alone (mayLead and decideLead in internal/landingshed/finalize_batch.go, othersQueued in finalize_queue.go), and does _lym/landing/summary.md or a ruling name each one?"
  - "Gate failure with no failed run: does failedWithNoFailingRun in internal/landingshed/finalize_batchgate.go tell a call the farm refused from a gate process killed mid-tier, and do the halt texts in handback.go and finalize_batchgate.go match both the chain path and the bisection path?"
  - "Text agreement: do the comments in internal/landingshed/finalize.go, the package doc in internal/landingshed/doc.go, pattern/PATTERN-landing.md and docs/overview.md match the code on when a pre-verified run leads a batch, which gate calls run under the batch's gate mark, and when a failure is bisected?"
---
