# Card 14 — reedcli-rig

**Create:**
- `plan:internal/reedcli#newRigHub` -> `func newRigHub(t *testing.T) *hubforge.Hub`
- `plan:internal/reedcli#newRigHubAndServer` -> `func newRigHubAndServer(t *testing.T) *hubforge.Hub`

**Edit:**
- `internal/reedcli#deferHubRelease`
- `internal/reedcli#envelopeError`
- `internal/reedcli#selvagePaneID`
- `internal/reedcli#mustRunReed`
- `internal/reedcli#splitForeignPane`
- `internal/reedcli#pollProcessGone`
- `internal/reedcli#runReedCLINoFatal`
- `internal/reedcli#waitForCondition`
- `internal/reedcli#stopWatchedSession`
- `internal/reedcli#fakeStrandOps`
- `internal/reedcli#fakeStrandOps.Down`
- `internal/reedcli#fakeStrandOps.ResolveStrandGUID`
- `internal/reedcli#fakeStrandOps.MarkRetiring`
- `internal/reedcli#fakeStrandOps.RemoveStrand`
- `internal/reedcli#fakeStrandOps.Status`
- `internal/reedcli#linuxDescendantClosure`
- `internal/reedcli#linuxArgvHasBinary`
- `internal/reedcli#linuxArgvHasFlagValue`
- `internal/reedcli#linuxTmuxSocketPids`
- `internal/reedcli#linuxHubHolders`
- `internal/reedcli#pwshBinaryPath`

**Uses:**
- `internal/reedcli#hubHolders`
- `internal/reedcli/doc.go`

**Intent:**
D4's one rig for reedcli: `internal/reedcli/smoke_test.go`, which already holds the smoke helpers and no test function.
It stays a support file: no test function, no `tiergate.Require`, no tier named.

- Two hub starts, kept apart (D4).
  `newRigHub` is `hubforge.CopyHub(t, hubforge.Shape{Anchor: "."})` alone, returning the `*hubforge.Hub` itself, with no wrapper type (`PATTERN-test-isolation`);
  the tier1 window flow (card 15) calls only it, so a tier1 test registers no tmux key.
  `newRigHubAndServer` calls `newRigHub` and then `tmuxkit.KillOnCleanup` on `reedengine.ServerName(h.Path)` before any reed boot;
  only tier2 flows call it.
  A flow whose subtest must register its key after reed's first boot calls `newRigHub` and registers the key itself (D4).
- `deferHubRelease` loses both `os.Chdir` calls: it no longer moves the process out of the hub before its release probe, nor back after.
  Three callers still change the working directory into the hub at this card:
  `TestSmokeCrashRecovery` (until card 16), `TestSmokeClaudeResumeRecallsCodeword` and `TestSmokeRemoveLastStrandThenAddRunsTheNewCommand` (until card 19).
  Each calls `deferHubRelease` before `t.Chdir` (`smoke_resume_test.go:93,95` and `:207,209`, `smoke_lifecycle_windows_test.go:34,36`),
  and cleanups run last-in first-out, so the directory is restored before the release probe runs.
  It keeps its signature; its callers already pass the worktree, as the overview's `## Shared Decisions` records.
- The shared helpers listed under `**Edit:**`, `pwshBinaryPath` apart, which is already there, move into the rig verbatim, with their doc comments:
  the ones the flows of cards 15 to 18 share across files, `fakeStrandOps` with its methods, which `TestRemoveDetach` and the down verb's tier0 test use (D4),
  and the process-tree helpers of `smoke_proctree_test.go`, which `smoke_test.go` alone calls.
  `smoke_proctree_test.go` is left holding only its package clause; card 17 deletes it.
  A helper with one owner stays with its test (D4): `listingLog`, `listerEnv`, `runVerb`, `statusNames`, `listRows`, `eventually` and `settled`.
- The rig's header comment drops its stale `tmux || llm` constraint note and lists the two starts.
  `pwshBinaryPath`'s doc comment names `smoke_proctree_test.go`, which card 17 deletes; it is rewritten to say the Linux probes read `/proc`.

The OS-suffixed `smoke_procalive_linux_test.go` and `smoke_procalive_windows_test.go` stay apart, since each compiles on one platform only.
No test changes behaviour; the moved helpers are proved by the tests that call them.

**ImpactSummary:** test-only; reedcli's shared helpers gather in `smoke_test.go`, two hub starts are added and the release helper stops changing the working directory.

**Commit:** 14: reedcli: gather the test helpers into one rig with two hub starts
