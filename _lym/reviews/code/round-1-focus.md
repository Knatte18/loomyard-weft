---
round: 1
focus:
  - "internal/fsx/fsx.go AtomicWriteBytes as now used by writeArbiterJSON, writeRecord and restoreRecord: compare the permission bits of the resulting file with what the replaced os.WriteFile calls left, both for a new file and for an existing one, and settle whether any reader, writer or check of these records depends on them."
  - "internal/fsx/fsx.go temp files in the arbiter directories and beside the decision and amendment records: a kill between CreateTemp and Rename leaves a .tmp- file behind. Settle how each directory's listings, dirty-tree or drift checks and path-scoped or wholesale commits treat that leftover."
  - "Consumers of attempt.json, envelope.json, the in-flight marker (internal/loomengine/arbiter.go, internal/shedarbiter) and the two records restored through restoreRecord (internal/loomcli/decision.go): settle whether any of them relies on the file being rewritten in place, for example a held handle, a watch on the file, a lock on it or a link to it."
  - "The new tests in internal/loomengine/arbiter_test.go and internal/loomcli/decision_test.go: settle which changed write paths each one would catch reverting to os.WriteFile, including the writeRecord wiring in newDecisionDeps, and whether their names and comments claim only what they check."
---

Seed pass over a two-commit diff that moves both writes named in the Goal to `fsx.AtomicWriteBytes`.
The entries point at where the new helper may differ from the calls it replaced, and at what the new tests cover.
