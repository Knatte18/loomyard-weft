---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: handler
    location: internal/configengine/layers.go:479
    summary: "The way forward for a moved key whose new path is a machine key names two board-dir writes but omits boardDirWayForwardClause, so a task session is not told that the orch runs them."
    fix: "In internal/configengine/layers.go, machineMoveWayForward, add %s at the end of the machine-key format string, after `there`, and pass boardDirWayForwardClause as its last argument. The constant is unexported in the same package (internal/configengine/config.go). Leave the default-layer branch alone, since defaultLayerWayForward already ends with the clause. The existing test row asserts substrings that this change keeps, so it needs no edit."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/shared-libs/configengine.md:104
    summary: "The Moved keys section says every layer's refusal names that layer's reconcile command and every reconcile moves the key, which is untrue of the machine layer's new refusal."
    fix: "In docs/shared-libs/configengine.md, section Moved keys, add after the paragraph's sentence on reconcile that no reconcile touches a machine file. Say that the refusal of an old name there names `lym config <module> --layer machine --unset <old>` and then a `--set` of the new path, in the machine layer when the new path is a machine key and in the hub's default layer otherwise. Limit the two existing claims, on the reconcile way forward and on every reconcile moving the key, to the other layers. Write one sentence per line."
  - id: F3
    severity: LOW
    class: consistency
    origin: handler
    location: internal/dobbyengine/intake_test.go:497
    summary: "The new case asserts a line owed with no fresh note, inside a subtest named AnIntakeConclusionOwesALineOnlyWhileANoteIsFresh, and never shows that the owed line goes out."
    fix: "In the unreadLevel case of internal/dobbyengine/intake_test.go, give unreadLevel.notes the same fresh halts note that withNote uses, before the intakeStep call. Keep the original Intake.Level function in a variable before replacing it. Keep the present assertions on the error, the intake line and LineOwed. Then restore the function, call unreadLevel.tick(minute(1), false), and assert exactly one triage line, listing fresh. Unverified: that this tick posts the line in the harness, and that the case still fails when intakeStep returns the level error before setting LineOwed; run the package's tier0 tests to check the first, and read or try the old order for the second."
---

The diff makes the four changes the board entry asks for, and each of the first three has a case in an existing test.
No finding is blocking.
`lym gate test ./internal/configengine ./internal/dobbyengine ./internal/loomcli` passed in tier0: 3369 passed, 0 failed, 28 skipped.
I did not run the printed `lym config` commands, since they write a hub's config; I followed them through the config verb's code.

### [LOW] The machine-key way forward omits the clause for a session that may not run it

**Location:** `internal/configengine/layers.go:479`

**Issue:** `boardDirWayForwardClause` is documented as ending "every refusal that names a verb writing under the board dir" (`internal/configengine/config.go:26`).
A machine override lies under the board dir (`MachineFile`), and `setModule` sends a machine-layer write through `refuseHubWrite`, which refuses a task session.
The branch for a non-machine destination ends with the clause through `defaultLayerWayForward`; the branch for a machine destination ends at "there".
The commands themselves are right, and the config verb's own refusal also names the orch, so the severity is LOW.

### [LOW] The configengine doc still describes only the reconcile way forward

**Location:** `docs/shared-libs/configengine.md:104`

**Issue:** The section says a layer holding an old name is refused "with the way forward naming that layer's reconcile command", and that every reconcile moves the key in the file.
The machine layer's refusal now names an unset and a set, because no reconcile touches a machine file (`pattern/PATTERN-config-layers.md`, Machine layer).

### [LOW] The new intake case contradicts the name of its subtest

**Location:** `internal/dobbyengine/intake_test.go:497`

**Issue:** The subtest's name says a conclusion owes a line only while a note is fresh.
The new case has no note and wants `LineOwed` to be true.
Both hold in the code, since the triage step clears the flag later in the tick and the case calls `intakeStep` alone, but the case reads as the opposite of the name.
It does fail without the fix, because the old code returned the level error before setting the flag.
With a fresh note and a following tick it would also show the outcome the fix is for: the line goes out.

## Focus verdicts

- **Printed commands of `machineMoveWayForward`:** they run from the refused state.
  `Unset` validates nothing before it writes, a nested old key is removed with a mapping it leaves empty, and the load check passes once the only refused key is gone.
  The default-layer set loads the board file alone, so the machine file does not block it.
  The user supplies `<value>`, so a different value shape is theirs to write.
  F1 is the one gap.
- **Order in `ValidateMachine`:** a key both moved and retired is refused as moved, as in `ValidateLocal`.
  Several moved keys are named one at a time, in sorted order.
  `LeafPaths` refuses an unparseable or non-mapping document before the new check.
- **`stricterVerdict` and `planCellFold`:** both callers fit the new doc comment, and known and empty verdicts give the same result in both name orders.
  An unknown verdict is covered under Rejected.
- **`intakeStep`:** every path on which `concludeIntake` reports a conclusion now tries to owe the line.
  The only caller logs the error through `stepFailed`, which the joined error does not change.
- **Tests:** each new case fails without its fix.
  F3 covers the intake case's name.

## Rejected

- `lens:code-correctness`, the printed unset is rolled back when the machine file holds a second refused key: `gate` is the only module found with both a machine key and a move table, and it has one moved key. The case needs a second key that the layer also refuses, the rollback rule in `newLoadFailure` is older than the diff, and its message names the second key.
- `lens:code-correctness`, an unknown `note-to-task` verdict drops a folded `operator` while the report line says it moved: the old code gave the same result in both name orders, and the entry asks only for the stricter of two verdicts, which an unknown value has no rank in.
