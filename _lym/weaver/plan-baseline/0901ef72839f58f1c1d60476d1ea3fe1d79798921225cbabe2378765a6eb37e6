# Card 6 — reedengine-tier2-rig

**Edit:**
- `internal/reedengine#seedReedConfig`
- `internal/reedengine#waitUntil`
- `internal/reedengine#windowOfPane`
- `internal/reedengine#attachGeometryPTY`
- `internal/reedengine#attachGeometryPTY.drew`
- `internal/reedengine#attachGeometryPTY.forget`
- `internal/reedengine#startInPTY`
- `internal/reedengine#waitForClientAttached`
- `internal/reedengine#mustTmuxOutput`
- `internal/reedengine#newIntegrationEngine`
- `internal/reedengine#newColdScratchEngine`
- `internal/reedengine#scrubProbeEnv`
- `internal/reedengine#newHubEngine`
- `internal/reedengine#bootOwnServer`
- `internal/reedengine#newOwnServerEngine`
- `internal/reedengine#engineOnSocket`
- `internal/reedengine#firstPaneOf`
- `internal/reedengine#paneField`
- `internal/reedengine#panePID`
- `internal/reedengine#openPaneWindow`
- `internal/reedengine#splitPane`
- `internal/reedengine#setWindowOption`
- `internal/reedengine#openSecondSession`
- `internal/reedengine#ownWindow`
- `internal/reedengine#foregroundPaneCommand`
- `internal/reedengine#waitForPaneCommand`
- `internal/reedengine#sessionPaneIDs`
- `internal/reedengine#startSessionNamed`
- `internal/reedengine#readSessionGeneration`
- `internal/reedengine#readOrEmpty`
- `internal/reedengine#ownWindowDisplay`
- `internal/reedengine#ownWindowNumber`
- `internal/reedengine#ownWindowPaneOrigin`
- `internal/reedengine#openRawWindow`
- `internal/reedengine#leaveCorpse`
- `internal/reedengine#lymSleepStub`
- `internal/reedengine#otherSessionPane`
- `internal/reedengine#attachedSession`
- `internal/reedengine#attachOneClientPerSession`
- `internal/reedengine#stateStrand`
- `internal/reedengine#bindingsClientCols`

**Create:**
- `internal/reedengine/realtmux_pty_linux_test.go`
- `internal/reedengine/realtmux_pty_other_test.go`

**Uses:**
- `internal/reedengine#newSharedServerEngine`
- `internal/reedengine#shortenWaits`
- `internal/reedengine#recordTmuxCalls`

**Intent:**
D4's one rig for reedengine's tier2 flows: `internal/reedengine/realtmux_helper_test.go`, which already holds `newSharedServerEngine`, `shortenWaits` and `recordTmuxCalls`.
Every member listed under `**Edit:**` moves into it verbatim, with its doc comment; none changes its signature or body.
They are the helpers that `contract_integration_test.go` and the pty harness of `attachgeometry_integration_test.go` host today (D4),
and every other helper of a tier2 file that more than one test file uses, from the helper inventory:
the server starts, the pane and window probes, the pty harness and the client attach helpers.
`stateStrand` moves too, since the tier0 `strandplan_test.go` uses it beside `strandops_integration_test.go`.
A helper only one file uses stays there and moves with its test into its family file (cards 7 to 10).

The rig stays a support file: it holds no test function and calls no `tiergate.Require`, so it names no tier (`PATTERN-test-speed`).
`realtmux_helper_test.go` keeps no build constraint.
The pty harness cannot compile off Linux: `startInPTY` sizes the pty with `unix.IoctlSetWinsize` and starts its child with `syscall.SysProcAttr{Setsid: true, Setctty: true}`
(`attachgeometry_integration_test.go:5-9,70-80`).
So `attachGeometryPTY` with its methods, `startInPTY`, `waitForClientAttached`, `attachedSession` and `attachOneClientPerSession` move instead into the new
`internal/reedengine/realtmux_pty_linux_test.go`, which carries `//go:build linux`.
The new `internal/reedengine/realtmux_pty_other_test.go`, `//go:build !linux`, declares the same names with the same signatures,
each body calling `t.Skip` with the reason that the pty harness runs on Linux only, so the untagged family files of cards 7 to 10 compile on every platform.
`internal/reedengine/realtmux_pty_linux_test.go` is untagged in the test-tier sense: a support file with no test function, whatever its build constraint.
`internal/reedengine/realtmux_pty_other_test.go` is untagged in the test-tier sense: a support file with no test function, whatever its build constraint.
`scrubProbeEnv` moves to `realtmux_helper_test.go` because `newColdScratchEngine` reads it,
and `attachedSession` moves to the Linux pty file, with a counterpart in the other, because `attachOneClientPerSession` returns it.
The overview's `## Shared Decisions` records why the rig spans three files.
`attachgeometry_integration_test.go` is left holding only its package clause; card 10 deletes it once no family card needs its path.
`newTestEngine` and the `fakeTmux` of `faketmux_test.go` stay where they are, for the tier0 tests (D4).
No test changes behaviour, so the moved helpers are proved by the tier2 tests that call them, unchanged.

**ImpactSummary:** test-only moves of shared tier2 helpers into the rig file of reedengine and its Linux pty file, with skipping counterparts off Linux; no signature, body or production code changes.

**Commit:** 6: reedengine: gather the tier2 helpers into one rig
