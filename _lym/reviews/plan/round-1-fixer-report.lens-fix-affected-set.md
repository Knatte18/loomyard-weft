```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun each set-premise finding's search and check that the fix covers every member of the set.

**Findings I left unchecked:** F7, F15, and the findings whose premise is not a set (F2, F4, F8 to F13). For F7 and F15 the parent's context already holds the searches (`machinename_test.go`'s `os.Hostname(` scan; the `strayfiles_test.go` and `strayfiles_integration_test.go` rows), so I did not rerun them.

**What I checked:**
- **F1 ruling (references to farmkit):** no `farmkit`, bare `Start` or bare `Install` reference is left in `00-overview.md` or cards 01–18. Every server start in cards 13, 15 and 16 goes through `lymbin.InstallFarm` and `lymbin.StartFarm`.
- **F3 (sites that say "redial at once"):** the wording now matches in all of them: the overview's Shared Decision (`00-overview.md:61-63`), card 11 at lines 36, 43 and 56, and card 13 at line 59.
- **F5 (sites where the protocol version stood for the handshake version):** the only `ProtocolVersion` left outside card 8's definitions is card 11:34, the `Hello` send, which is correct. Card 16:55 now fills the pairing from `HandshakeVersion`, and card 16 lists it under Uses.
- **F6 (moved test helpers that staying gatecli tests use):**
  - The helpers `tierrun_test.go` uses from the moved test files are exactly the review's list: `processCapLine` (line 374), `memoryGuardLine` (line 452), and `testRunFlagPrefix`, `guardTree`, `guardLimit`, `guardFloor`, `guardTestDir`, `guardFilter`, `testBinaryPath` and `testBinaryPID` (lines 452–494). In `green_test.go` and `test_integration_test.go`, `guardFilter` and `guardRun` are local variables, not references to the moved helpers.
  - The struct literals `processCap{...}` (`tierrun_test.go:338`) and `memoryGuard{...}` (line 467) are replaced by the scripted seams in card 5's rewrite.
  - The `guardKill` and `runStops` uses at lines 704–715 sit in `TestRunStopsSlicePressureOnly`, which card 5 deletes and moves into `TestStops`.
  - `cli.go:238` and `cli.go:241` are the fields of `testRequest`, which card 5 already lists under Edit.
  - `tierrun.go:185` already prints the process-cap line, so the stderr assertion of the scripted process-cap row still holds.
- **F14 (long-lived loops of the server and listener):** card 9 (`heartbeat.go`), card 11 (`dial.go`) and now card 13 (`accept.go`) each join `unboundedWaitFiles`. That matches existing accept-loop servers already on the list, such as `internal/boardserve/run.go` and `internal/creelengine/server.go`.

No findings.

Tool calls:
1. Grepped the plan for farmkit, redial and version wording, to rerun the F1, F3 and F5 searches over the files as they now stand.
2. Grepped the staying gatecli test files for top-level symbols of the moved test files; my context held only the review's list of them.
3. Grepped the staying gatecli files for unexported symbols of the moved source files; my context lacked them.
4. Showed where `memoryGuard`, `processCap` and `guardKill` are used in `cli.go`, `tierrun.go` and `tierrun_test.go`; my context lacked those lines.
5. Read the `unboundedWaitFiles` list and the Constraints line on long-lived loops; my context lacked both.
