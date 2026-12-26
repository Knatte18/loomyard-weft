```yaml
lens: code-affected-set
outcome: reported
```

Task: review the code-affected-set lens, meaning what the diff's changes force outside the lines it touches.

## Affected sets

1. **`Engine.TrustDismissSequence` returns one step, either a move or an Enter alone**
   - Covered: both implementations, the interface comment, both callers in `paneinputs.go`, and both engines' `TestTrustDismissSequence` tables.
   - Covered: the `claudeengine/doc.go` "Startup screens and keys" section still holds. `shuttlefake` and `fakeEngine` are neutral, and the default single Enter fits the contract.
   - **Not covered:** one row of `TestStartup_GateNeverClearsUntilWindowExpires` scripts a sequence the contract now rules out (F2).
   - The Codex trial report (`docs/research/codex/engine-trial/…pane-load…:34`) records `Up`, `Enter`. It is a dated measurement at a named commit, so it is not stale.
2. **`gateSelectSettleMS` and `optionMoveSettleMS` removed**
   - No reference is left. `PaneInput.SettleMS` is still used by `codexengine` `ComposeSend`, and its comment still holds.
3. **Dismissal gap spaces only confirmations with no move between them**
   - Covered: the `run.go` field comment, the `checkLivenessTick` comment, the `doc.go` Startup section, and the reset in `accountrelaunch.go:299`.
   - **Not covered:** the `dismissalGap` docstring and the `liveness_every_n_polls` comment in `template.yaml` (F1).
4. **`AcceptStartupGate`'s bool now means confirmed, not sent**
   - `smoke_llm_test.go:57-72` is its only caller, and it is correct. After a move the call returns false. `Idle` on a gate with no input box gives `StallNoInputBox`, so the loop calls again.
   - Covered: `doc.go:306`. `TestProviderSeamImportRule` pins the name and signature, which are unchanged.
   - **Not covered:** the names and failure message in `TestRunner_AcceptStartupGate` still say "sent" (F3).
5. **Log lines**
   - "dismissed startup gate" is asserted only at `startup_test.go:644`, on Enter plays, and still holds.
   - The "dismiss trust prompt" and "sends again" lines asserted in `wait_test.go` are unchanged.
   - Nothing reads the new "moved the startup gate's caret" line by name.
6. **`wait.go` shrank and the test was renamed**
   - The ratchet value of 1914 matches the file. No reference to `TestStart_LoneEOLMarkBoxTakesStartupSends` is left.
7. **Rule documents, stencils and commit message**
   - `PATTERN-reed-panes.md:57` (trust-prompt dismissal as an explicit key delivery) and `PATTERN-shuttle-provider-seam.md:21` still hold.
   - `docs/overview.md` and `claude-trust-dialog-repro.md` still hold.
   - The diff touches no stencil and declares no PATTERN change.
   - The commit's `Root-Cause:` trailer names the defect the diff removes. There is no departure trailer, and none is needed.

## Findings

**F1: LOW, consistency, `internal/shuttleengine/wait.go:98` (also `internal/shuttleengine/template.yaml:3`)**
- Summary: both texts still state the old gap rule without its new exception. The docstring says "the spacing of startup-gate dismissals", and the operator-facing comment says the multiple "also spaces startup-gate dismissals". A confirmation that follows a caret move is no longer spaced.
- Evidence: `paneinputs.go:90` and `:97-98` (a move clears `run.dismissed`), and `start_test.go`, which asserts a second gate accepted 2 s after the first under a 10 s gap.
- Fix: say in both places that it spaces two confirmations with no caret move between them.

**F2: LOW, consistency, `internal/shuttleengine/startup_test.go:603-611`**
- Summary: the row "a play that sends its first key and fails a later one starts the gap" scripts `{Enter, Down}`. The changed contract says the confirming Enter "is returned alone", so no engine can produce that sequence. The row now tests input the contract rules out, which `scribe:testing` says to delete ("Write no test for wrong use").
- Evidence: `engine.go:184-185`, and both engines return exactly one key (`claudeengine/startup.go`, `codexengine/pane.go`).
- Fix: delete the row with its `failKey` and `twice` support, if nothing else uses them.

**F3: NIT, consistency, `internal/shuttleengine/startup_test.go:2571-2577`**
- Summary: the result is still named `sent`, checked against `wantSent`, and reported as "AcceptStartupGate sent = …". The bool now reports a confirmation. The new `moves` row sends a key and expects `wantSent` false, so the name contradicts the row.
- Evidence: `paneinputs.go:52` and `:72-74`.
- Fix: rename to `accepted` and `wantAccepted`, and change the message to match.

## Tool calls
1. `startup_test.go:515-562`, a search for the log strings and `SettleMS`, and the `PaneInput` type: my context lacked the gap test's doc comment, the log readers and the users of the removed settle.
2. A search for gate and trust wording over `internal`, `cmd`, `contracts`, `pattern` and `docs`: my context had only file names for most hits.
3. The Codex trial report's preamble, `test-redundancy.md`, and a search for the renamed test: needed to tell dated records from live docs.
4. `claudeengine/doc.go`, `hubDelivery.Idle`, `SessionIdle` and `InputBoxText`: needed to check that the smoke test's loop continues after a move.

I created no throwaway repository.
