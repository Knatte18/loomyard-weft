# loomcli queued Finalize tests as four flows over registered templates, their rules at tier0 in landingshed

`ts-loomcli-queue-flows` · Task · enhancement, loom, landing, docs · starting · Worktree-Create

Decision record: [Sketch](decision-ts-loomcli-queue-flows.md)

Filed from the Sketch `ts-loomcli-collapse`.

Takes: The fourteen tests in internal/loomcli's finalize_queue_integration_test.go, finalize_queue_batch_test.go, finalize_queue_bisect_test.go and finalize_queue_landing_test.go (2,553 lines, the queueHub helpers included, queueHub embedding parentpush_integration_test.go's parentFixture), and the per-binary stencil cache seedStencilCopies in hubfixture_helper_test.go. This part also builds, for its own flows only, these steps of decisions a later part lists: D2's step rule, applied to each phase of the fourteen tests, with three of D2's four critical effect kinds as named steps of its flows (a guard tripping during a gate so nothing moves, a landing lost and landed again, a restore that would lose a file); D7's rule for the queue hub, one registered internal/hubforge template per flow start state and its stencils from seedStencilCopies, replacing the stencilkit.Seed call at finalize_queue_integration_test.go:67; and D1's 6 s flow bound and traced git process count, made with D1's command, overlap rule and load rule, as D11 asks of each task; and D11's own asks of each task, its D10 update and a change description naming which of D1 to D10 it carries, the D11 review criterion being carried by the later parts since it names D1. Where the four D3 rules sit today: the give-up after repeated rebuilds is the builds loop of leadBatch in internal/landingshed/finalize_batch.go; the prune that waits for a dead leader's landings is the Backstop-then-Prune order of step 1b2a in finalize.go, over internal/landingqueue's Store; the ledger skip is the PushSkipped guard before WriteLedgerLanding in finalize_batch.go; the held, rewritten and dropped classification has no single block, its nearest pure code being decideQueueAction and outcomeFacts in finalize_queue.go, so the run locates it and leaves a function already pure and tested at tier0 where it is, per D3.
Delivers: Four queue flows at tier1 (a run that lands alone, a batch, a failed batch that bisects, an index row), each over a copy of its own registered template, adding no run while it runs, and each at most 6 s alone; pure functions in internal/landingshed for the four D3 rules D4 names, with tier0 table rows, called by the code they came from; the git process count of its own cut; the study's preamble and README entry updated with what it acted on of rank 3 and its figures.
Exports: The landingshed pure functions for the rebuild give-up, the dead-leader prune wait, the ledger skip and the landed outcome classification, each called in production by the landingshed code it came from (leadBatch in finalize_batch.go, step 1b2a in finalize.go, the ledger write in finalize_batch.go, the outcome reader); the queue flows' template registrations are test-only, called by the flows in this part.

The part changes these packages:

- internal/loomcli (about 1150 changed lines)
- internal/landingshed (about 480 changed lines)
- docs/research (about 25 changed lines)
