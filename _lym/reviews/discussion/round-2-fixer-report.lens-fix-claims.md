```yaml
lens: fix-claims
outcome: reported
```

Fix-claims lens: checked whether each sentence the fix added or rewrote holds against the code at HEAD.

- LOW — D3 Bound, "What the tent's edits still reach stays within the target worktree's own session, since reed's kills read that session's panes alone (`internal/reedengine/reconcile.go:34`)".
  The claim holds, but the citation covers only reconcile's kill sets.
  The other two kills the paragraph relies on are the relaunch's replaced-pane kill and a hold's or end's strand-pane kill.
  Each is limited to the session by its own listing: `internal/reedengine/spawn.go:161-167` (`listWindowPanes(e.SessionName())`) and `internal/reedengine/strand.go:815-824` (`paneIDsInSession`).
  Cite those as well, so the bound rests on every kill it names.
- LOW — D2, "the pane's tmux options carry only the strand's name (`internal/reedengine/paneoptions.go`), so no pane option is a key".
  The panes also carry `@strand` (the role label), `@lym_warn` and `@strand_color` (`paneoptions.go:44-71`).
  None of them is a GUID, so the conclusion stands, but "only the strand's name" is inaccurate.
  "carry no GUID: only the role, name, warning and colour" would be accurate.
- LOW — D5 `loom-step`, "which loom's driver runs today as a `lym loom step` subprocess (`internal/loomcli/drivewiring.go:422`)".
  `driverStep` calls `shedverbs.RunUntilStop` in-process.
  That call then spawns the `loom step` loop and waits on it (`internal/shedverbs/step.go:284-288`).
  The fresh-process premise holds for the loop, not for the call the citation points at; name `RunUntilStop`'s spawned loop.

The other changed claims hold at HEAD:
- **Tackler:** it starts with a nil gate, and its spec sets none of the refused fields (`tackler.go:281`, `tacklerprompt.go:121-136`).
- **Burler:** it reads the `--profile` file its caller names (`burlercli/run.go:168-177`).
- **Arbiter:** its gate reads the verdict file alone (`shedarbiter/call.go:376`, `prompt.go:202-212`).
- **Loom driver:**
  - `startLLMDriverArm` removes a dead driver strand (`start.go:82-92`).
  - `RenderDriverPrompt` takes the stencils, parent name, run id and watched marker (`driverprompt.go:58`).
  - `runnerMasterStarter` (`cli.go:258-272`) passes through to `StartGated`.
- **Webster:**
  - `websterengine.Run` is at `runlevel.go:382`, and `lym webster run` calls it (`webstercli/run.go:107`).
  - `NewVerifyGate` is at `verifygate.go:248`.
- **Run record:** the gate verdict exists only in memory, and only `Outcome` is saved (`wait.go:2064-2078`). A done run's directory is removed (`wait.go:2135-2145`).
- **Reed:** the relaunch's previous-pane kill reads `s.PaneID` (`spawn.go:94-101`), and the relaunch requires `Held` (`hold.go:108-110`).
- **Request cap:** `maxRequestBytes` is enforced by `readLine` (`server.go:268`).

I created no throwaway repositories.

Tool calls:
1. Read `tacklerprompt.go`, `tackler.go`, `burlercli/run.go`, `shedarbiter/call.go`, `shedarbiter/prompt.go` and `drivewiring.go:420`, to check the tackler, burler, arbiter and step citations, which my context held only through the subagent's summary.
2. Read `loomcli/start.go`, `driverprompt.go`, `loomcli/cli.go`, `runlevel.go`, `webstercli/run.go` and `verifygate.go`, to check the driver, master and webster citations, which my context held only through the summary.
3. Read the `RunUntilStop` doc, the `runDriverSpawnAndWait` doc and `wait.go:2064-2146`, to check the subprocess claim and the run-record claims.
4. Read `killReplacedOwnWindowPaneLocked` and `killStrandPanes`, to check D3's session-only kill bound, since my context held only `reconcile.go`.
