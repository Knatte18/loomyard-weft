```yaml
lens: coverage
outcome: reported
```

Coverage lens review of the test-cut-reed plan: I traced every decision and acceptance criterion to the card and test that carry it.

**Findings**

1. **MEDIUM — D3, window title for a prime or a task: the prime-or-task choice has no table row and no committed flow assertion.**
   - D3 lists "no worktree, no hub, prime or task, and the title fallbacks". Card 12's rows cover the hub (no worktree, no hub, a hub's worktree), the base-name fallback and an unresolvable prime. None covers prime versus task: `windowWorktree`'s prime flag comes from `fabricengine.IsPrimeWorktree`, and the title from `boardengine.ConsoleWindowTitle`, and both stay outside the pure functions.
   - Today the only assertion of the prime's ORCH title is the row `ThePrimeWorktreeTakesTheOrchTitle` (`internal/reedcli/terminalwindowtitle_integration_test.go:30`). Card 15 deletes that file and keeps only "one row of each wiring, not every case", so whether the prime title survives is left open. No task-title assertion exists anywhere.
   - Fix: card 15 names a prime-worktree title subtest (want `ORCH [<shortname>:P0] root`) and a task-worktree title subtest.

2. **MEDIUM — D6, the tier1 window flow: no subtest drives the `window` verb end to end.**
   - D6 says the tier1 flow "drives the window, placement, retile, enter-session, end-pair-processes and OOM-notice mailbox verbs end to end".
   - Card 15's subtests call `terminalWindowTitle`, `handTerminalWindow`, the placement request, retile mode, the retile refusal, `placeTerminalWindow` and enter-session. None runs `lym reed window <dir>` through `Command()` on the hub.
   - Fix: card 15 adds a `window` verb subtest on the hub. It runs through `clihelp.ExecuteIn` with the `reedCLI` open and hand seams stubbed, and asserts the envelope's `dir` and `title`.

3. **MEDIUM — D8, fidelity to the answer key: no card carries D8.**
   - The overview's Shared Decisions bullet on D8 defers the figures to "the change description, which no card writes, so no card carries them".
   - The rubric's "Fidelity to the answer key" bullet allows an uncarried decision only when it changes the task's own board entry. D8 does not.
   - Fix: card 19, the last card, measures the after figures with the uncarried runs D8 names, matches each to its `tier_runs` entry, and puts the before and after figures in its commit message for the change description to take.

4. **LOW — D6 and D3, the follow and switch validators: card 13 keeps one `cli_test.go` row per verb, against the record.**
   - The record says the follow and switch validators "join the existing validator table instead of keeping a `cli_test.go` row each". Card 13 keeps `missing client` and `follow missing session` in `TestCommand_Switch_RefusesBadFlagsAndNeedsNoRepository` (`internal/reedcli/cli_test.go:179`).
   - The card's reason is that those rows prove the pre-run is skipped outside a repository. The button rows and the success row already prove that skip for a verb on the same pre-run list (`internal/reedcli/cli.go:212`). Only the `switch` and `follow` names in that list go unproven, so either drop the two rows or state this as a departure in Shared Decisions.

5. **LOW — card 13, `TestTentedRefusals`: its `tentedRefusal(verb)` row calls only the error constructor.**
   - By the test-economy rule, "a test that calls only a refusal's error constructor does not reach the refusal". The refusal itself fires in `PersistentPreRunE` under `tenting.Inside()` (`internal/reedcli/cli.go:207`).
   - The `errors.Is` row adds nothing beyond the map-membership rows, so it should be cut.

6. **LOW — card 5, `TestPinArgvs`: the expected format strings come from the production constants.**
   - Card 5 names the formats in its expected rows "by their constants" (`statusFormatButtons` and the rest, `internal/reedengine/windowsize.go:52`). The test-economy rule takes expected values from literals, not from the code under test.
   - The order and `-g` scope rows still catch a wrong argv shape, but a changed format value cannot fail them. Use literal index-and-flag rows, or state that the format text is outside the row's claim.

7. **LOW — Shared Decisions, the hub release helper: the stated reason misreads the callers.**
   - The overview says `deferHubRelease` "keeps its hub argument … the hub path is what its rename probe needs". Its callers pass a worktree, as in `deferHubRelease(t, h.PrimeWorktree())` (`internal/reedcli/smoke_resume_test.go:207`). It already takes the worktree path D6 asks for.
   - The departure the decision records does not exist. Reword it to say the helper keeps its signature and drops both `os.Chdir` calls.

**Tool calls made**
- I ran `lym stencil list`, the `loom-fragment-test-economy` stencil, `TestTerminalWindowTitle`'s rows, the watchdog reap's prefix-sibling assertion, the order of `TestSmokeClaudeResumeRecallsCodeword`'s cleanups and the `kwinplace` verb constants as one shell command. My context lacked the stencil text and the bodies of those tests.
- I then read that command's saved output, because it overflowed the inline result.
