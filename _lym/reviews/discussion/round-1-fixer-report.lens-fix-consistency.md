```yaml
lens: fix-consistency
outcome: reported
```

Fix-consistency lens: checking that the change set agrees with its sibling decisions, criteria and cross-references.

**MEDIUM: D7's spent-rows bullet gives every row one fix attempt, but one culprit row has none**
- Changed text: D7, "Rows on `spentFixerSeats` drive it over a `fixer-spent` world … With one fix attempt each, these rows pin the fixer's spent end."
- Problem: `ACulpritLeaderWithNoAttemptLeftStopsWithNoFixer` builds `spentFixerSeats{}`, sets `FinalizeFixAttempts = 0` and asserts `seats.runs != 0` is false. It runs no session and needs the world with no recording, not `fixer-spent`.
- Evidence: `internal/loomcli/finalize_queue_integration_test.go:1867-1876`.

**MEDIUM: rows that lean on the default `spentFixerSeats` for a fixer turn have no world**
- Changed text: D7, the rewritten `spentFixerSeats` bullet and the fix-review bullet added for F13, beside the unchanged bullet "The default the test's deps take is the world with no recording".
- Problem: the F13 fix gave the rows that reach the fix review through the default seats their own world. The same twin was left for rows that reach a fixer turn through the default seats.
- Evidence: `AFailedBatchGateLeavesTheWorktreeOnItsUnmovedBranch` (`finalize_queue_integration_test.go:986-998`) sets no `FixerSeats`. Its file's own comment says it "runs a fixer turn on spentFixerSeats" (`:943`), and the default seats are set at `:91`. Under D7's new default that turn goes unanswered and the row fails. D7 names neither the row nor a world for it, and Scope's "or the default empty `shedfake.MergeShuttle`" has no fixer-seat twin.

**LOW: non-culprit spent rows get no gate fixture**
- Changed text: D7's culprit bullet, "the culprit rows over `fixer-spent` take that scenario's gate".
- Problem: only the culprit rows get the scenario's gate. `AnotherLeaderLeavesARunWhoseOwnFixerWorks` (gate `false`) and the parent-lock row at `:400-405` (`gate+"; false"`) also move onto `fixer-spent` with their own gates. That is left unsaid against D6's "every replaying test build[s] the same fixture".
- Evidence: `finalize_queue_integration_test.go:400-405` and `:522-527`; D6's fixture paragraph.

**LOW: the new runner seams have no matching acceptance criterion**
- Changed text: D3's added runner seams (the run-id source, the input sleeps through the clock) and the stamp-time scrub entry.
- Problem: the D3 criterion still pins only the engine's unset seams (a fresh session id, `date` stamps, no capture step). Nothing pins that an unset run-id source keeps `newRunID`, or that the scrub names the stamp-time variable, though D3's Bound states both.
- Evidence: Acceptance criteria, the "D3: an assertion in the Claude engine's existing launch tests …" line.

**LOW: D4 routes the project-directory rule through `shuttleengines`, which D3 never lists**
- Changed text: D4, "by the Claude engine's rule (`projectDirUnder` …), reached through `internal/shuttleengines`".
- Problem: `projectDirUnder` is unexported in `claudeengine`. D3, the section that lists what `shuttleengines` exposes to `llmrec`, does not name this export, and Scope's "engine seams … reached only through `internal/shuttleengines`" does not cover a rule export.
- Evidence: `internal/shuttleengine/claudeengine/transcriptread.go:151`; D3's lists of seams.

**LOW: `failingGate` cannot serve rows in two files as written**
- Changed text: D7, "`failingGate` takes the gate's check", with the moved rows in a separate OS-constrained file.
- Problem: `failingGate` and `culprit` are closures inside one test function. The bisect row stays in the old file and the culprit rows move, so they cannot share these closures unless they are lifted to package-level helpers. D7 does not say so.
- Evidence: `finalize_queue_integration_test.go:1723-1742`; D7's last paragraph.

Tool calls:
- Read the `AFailedBatchGateLeavesTheWorktreeOnItsUnmovedBranch` row (`finalize_queue_integration_test.go:986-1010`): my context had only the `:943` comment naming it, not the row body showing whether it sets `FixerSeats`.
