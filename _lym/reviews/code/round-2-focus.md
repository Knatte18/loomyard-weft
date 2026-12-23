---
round: 2
focus:
  - "Lock order in the walks: in internal/fabriccore/cleanup_test.go (walkCleanup), remotewarp_test.go (walkRemoteWarp) and the other walks over walkFlow in internal/fabriccore/flowwalk_test.go, does each walk fail when the engine asks for a read outside PhaseUnderLock or for the wrong field, wherever the decision record's D7 counts that order as a guard?"
  - "Shared driver against the engine: in internal/fabriccore/flowwalk_test.go, how does walkFlow treat the phase of a failed read and an answer that carries a refusal, does that agree with the engine, and do the walks built on it still check what their names and comments say?"
  - "Sole guards among removed rows in internal/fabriccore: for each refusal per verb and each stop ahead of a written record (reconcile sweep in reconcile_test.go, clone in cloneflow_test.go, junction wiring in junctions_test.go, adopt in add_test.go), would a remaining test fail if the stop were removed from the rule?"
  - "Claims in _lym/landing/summary.md: is each named remaining cover, each untested value and each test count or test-line figure true of the tree as it stands?"
---
