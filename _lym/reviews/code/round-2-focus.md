---
round: 2
focus:
  - "internal/websterengine/recheckbatch.go, RecheckFailedBatch: does the re-check judge a tree that matches what the done-check read (uncommitted or untracked files, a HEAD behind the failed head after a parent merge-in), and does every error path after BindHandles and RestampFingerprint leave state.json and the plan fingerprint consistent for the next verb?"
  - "internal/loomcli/decision.go (`--drops-create` refusal, planCreateTargetsReader) and internal/websterengine/runlevel.go (run-entry dead-end refusal): does each new refusal name a way forward that can clear its cause, and does a test reach it, per PATTERN-refusal-way-forward?"
  - "Signature changes (report key signature_changes) across internal/websterengine batchfail.go, recoverbatch.go and beginbatch.go, internal/weaverengine journal.go and verify.go, and the webster and weaver stencils: does every reader the stencils and the change description promise exist in code, including for a failed or recovered attempt and for batches after the next one?"
  - "contracts/stencils/webster/webster-body-implementer.md and contracts/stencils/weaver/weaver-template-batch.md baseline-capture stop: can a resumed fork learn of what its parent provided, given how Master re-forks a NEEDS_PARENT fork?"
  - "internal/webstercli/recoverbatch.go: do tests reach the re-check outcomes (done envelope, saves and syncs, early refusal) and the error and warning paths when the spawn then refuses?"
---

Focus targets the gating findings of the round judged; the sites above restate where to look.
