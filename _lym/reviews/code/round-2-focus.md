---
round: 2
focus:
  - "In internal/boardengine/replay.go, follow how changeEntry and removeEntry call checkRunLocks for a replayed body change. Settle whether a body change can pass the record lock on replay without its writer ever having been checked, including a local write made before the project record was held and replayed onto an origin where it is held, and whether a test in internal/boardengine/replay_test.go covers the refused and the allowed side."
  - "The change lets the operator or an orch correct the wording of a project body once the project record exists, while other writers stay refused. Settle whether every statement of that lock agrees with the code, in contracts/orchrole/role-beams.md, docs/overview.md, internal/boardengine/doc.go, the RecordWarning field comment in internal/boardengine/siblings.go, and test comments in internal/boardengine/runlock_test.go and internal/loomrecipe/pawlrecipe_test.go."
---
