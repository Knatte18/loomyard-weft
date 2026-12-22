```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that were carried out as proposed (lens `fix-proposal`).

1. **MEDIUM**: `_lym/landing/summary.md`, the new "`lym reed down`, `lym batten cancel` and a pair's teardown …" bullet (F7).
   - The bullet says that inside a tent "the worktree's `reed.json`, launch scripts and strand identity records are still deleted". This does not hold for the last two.
   - Both directories lie under the per-user lym state directory and are guarded paths, and a confined start refuses any write grant to them (`pattern/PATTERN-lym-files.md:105-115`).
   - In a tent, `RemoveLaunchScriptDir` and `RemoveStrandIdentityDir` therefore fail. `Engine.Down` only logs that at Warn (`internal/reedengine/lifecycle.go:736-741`) and still reports success.
   - `reed.json` lies in the worktree's `.lym`, so it can be deleted. The launch scripts and identity records stay.
   - This rests on the policy as the code and PATTERN state it; no tent was started.

2. **MEDIUM**: `_lym/landing/summary.md`, the reworded bullet "A session started with `shim` has the old shim directory first on its PATH …" (F8).
   - Tented sessions (`shuttle.tenting: true`) got the same shim first on PATH. At `123762f7c^`, `internal/shuttleengine/tentaccount.go:269` sets `confinement.PathPrefix = path.ShimDir`, and the shipped `grants.yaml:21` says a linked worktree's session "runs git through lym's git shim on the host".
   - The script is `exec <lym> gitshim "$@"` for every call. A tented session still running when the new binary is installed therefore loses all `git`, reads included.
   - The bullet names only sessions started with `shim`, under "What changes outside a tent". A reader with tented sessions running would not know to start them anew.
   - A revived tented strand is not affected the same way, since `Unwrap` drops the whole tenter start, PATH included.

F1–F6, F9 and F10: I built no breaking case. For F3 I relied on commit `3110d4d13`'s message and did not read `Bolt.Pull`. No throwaway repository was created.

Tool calls:
- Read the base `internal/tenting/gitshim.go` and shim-dir code; my context had only grep hits.
- Listed the pairteardown and cancel order lines and the `3110d4d13` message; my context lacked both.
- Grepped the base for tented starts' use of the shim; my context lacked it.
- Read the `EndForCancel` body and batten's cancel dependencies; my context lacked them. This call gave no finding.
