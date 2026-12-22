```yaml
lens: code-correctness
outcome: reported
```

Restated task: own the code-correctness lens for `c0bd9b424..HEAD`, by stepping each changed function, branch and error path through one concrete case.

Everything below is from reading. I ran no build, test, gate or tmux experiment.

**List (item, case run, verdict)**
- `gitexec.RealGit`: empty PATH gives a wrapped ErrNotFound, and a relative entry is skipped. Correct.
- `shuttleengine` tenting state `UnmarshalYAML`/`ConfigValue`/`state`: `shim` reads as off, bools work, any other value errors. Correct.
- `tentingrestart.go`: a tented session with a retired `shim` switch restarts as for off, and the refusal episode recovers. Correct.
- `launchWithTenter`: on without lym warns and starts unchanged, and off is unchanged. Correct.
- `tentConfinement`: an empty resolved PATH keeps the shell's PATH. Correct.
- `reviveLine`, tented line, path `""`: the shipped policy's `env.keep` lists PATH, so it reaches the session. Correct.
- `reviveLine`/`tenting.Unwrap`, stored untented shim line: not unwrapped. **Incorrect, finding 3.**
- `tenting.forAgent`, policy still declaring `git_shim_dir`: no case for it. **Incorrect, finding 4.**
- `tenting.InCodeStore`: unset store, outside a tent, or a dotgit error gives false. Body equals base. Correct.
- `reedengine` bindings and bar: brackets balance in the tmux conditions. Correct.
- `reedcli` down, run in a tent with the socket absent: **incorrect, finding 1.**
- `reedcli` wireLocation and list wiring: config error is returned. Correct.
- `pairteardown.EndForCancel`/`EndSession`/`endReedSession`, socket absent: **incorrect, finding 1.** Their other error paths are correct.
- `pairteardown.PushRun`: an empty ceiling is derived, and its error is returned. Correct.
- `battencli.pairSessionLive`, `creelcli.HubStrands`, socket absent: **incorrect, finding 2.**
- `fabricengine` Bolt commit and pull, push retry, records commit, merge readers, reset and delete, merge state, push classification, index: call failures return, and the write lock is released before the error check. Correct.
- `gitrepo` run/stdin/env, push destination, ref scan, in-process, mergetree: non-zero exit and empty output handled. Correct.
- `gatefixer` StopStrand; `gatecli` env, session env and farm; `loomcli` pair and step-stop runners: match base's plain branch. Correct.
- `webstercli` reset and `webstercore`/`websterengine` helpers; `claudeengine` audit; `state` write; `shuttleengines` access: call failures return. Correct.
- `farmlisten` peerRefusal/readPeer: peer pid 0 or an exited peer refuses. Correct.
- `beamcli` ensureCreelWhileTenting, `creelengine` server, `sandboxcli` run, `fabriccli` merge steps: correct.

**Findings**

1. **MEDIUM, `design`**, `internal/reedcli/cli.go` (engine wiring for down), `internal/pairteardown/reedsession.go:76`, `cancel.go:65`, `teardown.go:321`.
   - Summary: inside a tent, `lym reed down` and a pair's session end can report success and delete the reed state of a session that still runs.
   - Case: the pair's own tent has a private `/tmp`, so tmux's default socket is absent.
     - `Down` gets server pid 0 (`lifecycle.go:783`) and logs the failed kill-session at Debug only (`serverlock.go:95`).
     - It then removes `reed.json`, the launch scripts and the identity records, and returns nil (`lifecycle.go:731-744`).
     - `endReedSession` turns that into ended=true. For a gone worktree, `EndSessionByName` returns false with no error (`overlay.go:326-329`).
   - The policy grants write on the worktree and on `${bolt}`, which hold the reed lock and server lock, so neither lock stops it.
   - Base refused all three before ending anything (base `reedcli/cli.go:143`, `cancel.go:70`, `teardown.go:326`). summary.md says these verbs "fail where the tent blocks the terminal server's socket".
   - Limits: another pair's worktree is read-only in the tent, so its `Down` should fail at the reed lock. I did not read `noReedSessionLeftLocked`; if the tent can see the host's tmux process, `Down` may take another branch there.
   - Tension: the decision record says to build nothing in place, so the fix may instead be to correct the claim.

2. **LOW, `design`**, `internal/battencli/cancelcmd.go:575`, `internal/creelcli/goclient.go` (HubStrands).
   - Summary: an unreachable server in a tent reads as "no live session" or "no strands", where base refused.
   - Evidence: `cancelcmd.go:582` maps `IsNoServer` to false, `overlay.go:212` counts a missing socket as no server, and `serverpanes.go:110` returns an empty listing. Base refusals: `cancelcmd.go:580`, `goclient.go:194`.
   - I did not trace what each caller does with the empty answer.

3. **LOW, `design`**, `internal/tenting/paneline.go:84`.
   - Summary: a strand stored at `shim` revives with the removed shim directory still first on PATH.
   - Case: `'env' 'PATH=<shim>:'"$PATH" 'sh' -c '…'`. `cutTenterStart` finds no ` run` and returns the line unchanged. The revival filter then edits a quoted line, which the comment at `tenter.go:568` warns against, and `git` there execs the deleted `lym gitshim` (base `gitshim.go:100`).
   - summary.md discloses this for resumed sessions only. Sessions already running at `shim` have the same PATH, and lym's own git calls no longer skip that directory.

4. **LOW, `design`**, `internal/tenting/tenting.go:372`.
   - Summary: a policy still declaring `git_shim_dir` gets no lym refusal naming the way forward, although the removed tmpdir placeholder has exactly that case.
   - Evidence: `tenting.go:372-375` handles only `removedPlaceholderTmpdir`, and the value map at 384-395 leaves `git_shim_dir` unfilled. I did not read how tenter words its own refusal.

**Tool calls:** six reads, plus two skill loads the session hook asked for, so eight calls against your limit of six.
- reedengine socket and server handling: the diff does not show how a missing socket is judged.
- `cancelcmd.go` and `pairteardown` bodies: only their hunks were in context.
- Revival filter, commit helpers, `forAgent`, base helpers, policy temp grants: one hop beyond the hunks.
- `Down`, `EndSessionByName`, `pairSessionLive`, `env.keep`, `Unwrap`, `reviveLine`, `InCodeStore`: needed for findings 1 to 3 and the PATH case.
- Server teardown, locks, base refusal sites, policy grants: whether anything stops finding 1.
- The saved output of the previous call, which was truncated.
- Skills `scribe:conversation` and `scribe:prose`: reloaded after compaction.

**Throwaway repository:** none created.
