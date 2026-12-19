```yaml
lens: fix-claims
outcome: reported
```

Task: the fix-claims check on the sentences this fix added or rewrote, against the code at HEAD.

**1. MEDIUM: card 14 (`14-creelengine-delivery-action.md`), `TestDeliveryAction` wake rows, "an answered ring draws no bell".**
- The code does not hold this bound. In `internal/creelengine/deliver.go:326-333`, an answered ring has `unanswered` false.
- It then types no bell only in three cases: inside `ringAnswerWindow` with no turn end since the ring, while a waiter is live, or within `bellGrace` of the last waiter's end.
- Otherwise it calls `typeBell`. A coder writing the literal row as worded would assert "nothing" for facts that yield a bell.
- The row needs its condition stated, such as "an answered ring draws no bell while its waiter is live" (or "within the window with no turn end since").

**2. LOW: card 11 (`11-boardcli-intake-flow.md`), the PATTERN repoint sentence.**
- The replacement text opens with a double backtick and closes with a single one (``` ``TestIntakeFlow`'s rows … `internal/boardcli/intake_test.go`,`. ```).
- The exact line the coder is to write into `pattern/PATTERN-tent-exits.md` therefore does not render or parse as intended. Give it as a fenced line, or as plain prose naming the two rows and the file.

**3. LOW: card 18 (`18-creelcli-shared-hub.md`), "the steps D5 places there (`:689`, `:1595`, `:1826` and `:2176`)".**
- D5 also places `:663`, `:679` and `:1079` on the shared hub, with no daemon.
- The sentence should say these are the shared steps that use the daemon. The other three need no strand list.

The other claims I checked hold:
- the helper keep and move lists;
- the `newFlaggedEnv` fold (`OpenStore`, then `ReconcileFlags`, with one caller);
- the `forwardedStep` ordering;
- the `unreadable` causes;
- the inbound length check;
- the report listing top-level tests only.

Tool calls made:
- Read `internal/creelengine/flags_test.go:36-75` and grepped `newFlaggedEnv`. My context showed only the head of that builder and not its callers.
- Grepped `reconcileHub`, `entryOf` and `branchOf` across the boardengine tests (only `originreconcile_integration_test.go` uses them). My context did not show their users in other files.

No throwaway repositories created.
