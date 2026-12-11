---
round: 2
focus:
  - "Strand GUIDs as path elements: `launchScriptPath` and `stageLaunchScript` in internal/reedengine/panebin.go and `Engine.removeLaunchScripts` build file paths from a GUID that revive loads from the session-writable reed.json (`launchRevivedLocked` in internal/reedengine/lock.go, `LoadState` in internal/reedengine/state.go). Settle whether any GUID value can make lym write, source or remove a file outside the anchor's launch directory, and whether a test pins that."
  - "Placement of the launch scripts under the per-user lym state directory: compare PATTERN.md's `PATTERN-lym-files` entry and the rule lines and bullets of pattern/PATTERN-lym-files.md (durable and ephemeral state, machine-wide state, its record format and lock statements) with where and how the scripts are written. Settle whether the rules admit them, or whether a declared PATTERN change or a `Pattern-Departure:` commit trailer covers them."
  - "Session write grants over the launch directory `<user state dir>/reed-launch`: the pane shell sources files there outside the tent. Settle whether a session whose policy grants write on that directory or a parent of it is refused at start (`Runner.guardedPaths` in internal/shuttleengine/tenter.go), including when the directory does not exist yet, and whether any import added for it is allowed by `PATTERN-leaf-packages`."
  - "Lifetime of `<user state dir>/reed-launch/<hash>`: follow every way an anchor goes away, including `Engine.Down` in internal/reedengine/lifecycle.go, the gone branch of `Teardown.endReedSession` in internal/pairteardown/teardown.go, and a worktree removed by hand. Settle which of them remove the directory, and whether any removal can resolve to another anchor's directory."
---

The first two entries cover the points that bear most on whether the change closes the gap it targets and fits the repository's rules.
