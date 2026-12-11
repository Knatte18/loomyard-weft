```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced each function and branch the diff adds or changes, using concrete inputs.

**Functions and branches, the case I ran, and the verdict**

- `StrandIdentityDir` / `identityDir`: anchor `/a` gives `<state>/reed-identity/<hash8>`. A failing `UserStateDir` or `Hash8` returns a wrapped error. Correct.
- `RemoveStrandIdentityDir`: a missing directory goes through `os.RemoveAll` and returns nil. Correct.
- `identityPaths`: a GUID of `x.lock`, `../x` or `""` is refused with a Warn. `.tmp` is accepted, which is harmless. Correct.
- `ownsIdentity`: a record with a foreign worktree, or the same worktree on another socket, answers false. Correct.
- `writeStrandIdentityLocked`: with `StrandNameEnv` unset the starter is empty and `omitempty` drops it. A failed write logs a Warn and the add goes on. Correct.
- `updateOwnIdentityLocked`: a missing record is skipped at the Lstat. A foreign record, a found record with no change, and a change of `false` all return `errLeaveIdentity`, so nothing is written. Unparsable JSON logs a Warn. Correct.
- `bindStrandIdentityLocked`: pid 0 (`capPaneMemoryLocked` failed `display-message`) clears the binding. A binding identical to the stored one makes no write. Correct.
- `clearIdentityBindingsLocked` / `clearIdentityBinding`: a nil binding makes no write. Correct.
- `clearAllPaneBindingsLocked`: a directory listing of the engine's own anchor clears the records it owns. Correct for this anchor only; see finding 2.
- `deleteStrandIdentitiesLocked`: a read error is skipped with a Warn, a foreign record is kept, and the record and its lock are removed with `ErrNotExist` tolerated. Correct.
- `identityGUIDsLocked`: a missing directory lists nothing. Locks, dotfiles and non-regular entries are skipped. Correct.
- `strandGUIDsBoundTo`: a nil `paneIDs` gives none, and a strand with an empty `PaneID` is skipped. Correct.
- `addStrandLocked`: the record is written before the launch, and a failed launch deletes the record and the script. Correct. The reclaim before it has an ordering gap; see finding 3.
- `AddStrandUnless`, failed `SaveState`: the record is deleted. Correct.
- `ReplaceStrand`, failed post-add save and failed tail: the record is deleted. Correct.
- `removeStrandLocked`: deletes the records of `toRemove`. Correct apart from the save ordering in finding 3.
- `killStrandPanes`: clears the bindings of strands bound to the killed panes. In the removal path those strands are already gone and their records deleted, which is a no-op. Correct.
- `EndStrandProcess`: the binding is cleared twice, once in `killStrandPanes` and once explicitly. That is harmless. With `PaneID` empty, the explicit clear still runs. Correct.
- `reconcileLocked`: `clearedGUIDs` (gone or killed panes) clear their records. `clearConflictingPaneBindings` and `bindingsHeldIn` leave records alone. Correct.
- `upLocked`, `Resume`, `adoptPaneGenerationLocked`: each calls `clearAllPaneBindingsLocked` after a boot or rebirth, then replay binds again. Correct.
- `capPaneMemoryLocked`: returns 0 on the error paths and the pid on the no-user-bus and cap-failure paths. Correct.
- `Down` and pairteardown `removeGoneLaunchScripts`: `errors.Join` of two nil errors is nil. Correct.
- `TmuxSocketDirs`: with `TMUX_TMPDIR` unset or `/tmp/`, `filepath.Join` cleans the path and one directory comes back. With `TMUX_TMPDIR=/x` two come back. Matches tmux. Correct.
- `ServerSocketPath`: same resolution as `socketDirFromEnv`, and existing callers are unchanged. Correct.
- `tentGuards`: with BoltDir empty there is no server socket and no creel directory. With a hub but no shortname there is no creel directory. A failure of `lymtemp.ProcessRoot` is returned. Inside a tent the socket check is nil. Correct.
- `outsideTentGuards`: inside a tent it returns an empty guard. Revival and code-run checks passed no paths before either, so nothing is lost. Correct.
- `creelHubSocketDir`: `<lym-uid>/creel/<short>-<hash(hub)>`. `hubOfBolt` gives back the hub, since `BoltDir` is `Join(hub, _bolt)`. Correct.
- `checkStart`: the readable refusal comes before the writable one, then the socket check. `reach` returning `ErrRefused` goes to `refusedStart`. Correct, but the error text can be wrong; see finding 4.
- `codeRunConfinement` / `reviveLine` with tenting off: they return before any check, as the record's D8 decision asks. Correct.
- `launchWithTenter` / `checkSessionStart`: guards come from `tentGuards`, and `checkTenterStart` keeps the refusals. Correct.
- `CheckSockets`: a canary directory is listed twice but made once. The canary is listed, deduplicated and mapped back to its directory. A failed `listenCanary` after an earlier canary still closes that one through the deferred close. Closing a Go unix listener unlinks its socket file. An unreadable listed directory is an error. Correct.
- `listenCanary`: a missing nested directory is created by `MkdirAll` with mode 0700 under the umask. Correct.
- `SocketProbeReport`: a stale socket gives ECONNREFUSED and is not reached, and a plain-file bind target fails. Correct, but any bind error counts as "not reachable"; see finding 1.
- `runCheck`: on a non-zero exit, stdout is now appended to the error output. Correct.
- reedcli `socketProbeCmd`: the pre-run skip and the flags line up. Correct.

**Findings**

1. **LOW, design.** Location: `internal/tenting/sockets.go:195`.
   - **Summary:** `SocketProbeReport` treats every `net.Listen` error as "cannot bind". When a guarded directory's path plus `.tenter-bind-xxxxxxxx` (21 bytes) goes past the 107-byte `sun_path` limit, the bind fails with EINVAL or ENAMETOOLONG for every tent. A tent holding a socket grant there then passes unseen.
   - **Exposed directories:** the identity, broker and creel directories are checked by bind alone, so a long home or state path, or a long `TMUX_TMPDIR`, silently disables their check.
   - **Contrast:** the canary path reports the same over-long name loudly (`listenCanary`, `sockets.go:141-143`).
   - **Evidence:** `sockets.go:193-200`; the path limit is in `reedengine/socketfile.go` (`unixSocketPathLimit`).

2. **LOW, design.** Location: `internal/reedengine/identity.go` `clearAllPaneBindingsLocked` (diff `005`, lines 253-260).
   - **Summary:** at a server rebirth, only the booting engine's anchor directory is cleared. Other worktrees of the same hub server keep bindings to pane ids the reborn server reuses, until their own engine runs `adoptPaneGenerationLocked`.
   - **Mitigation:** the pane pid in each binding is the only guard against a false match.
   - **Cause:** this follows from the `<anchor hash>/<guid>` layout. With the record's `<socket key>/<guid>` layout, one listing would clear every record of the server.
   - **Evidence:** `identity.go` 253-260; `lifecycle.go:689`/`:797`; `generation.go:153`.

3. **LOW, design.** Location: `internal/reedengine/strand.go:505-506` and `:654-658`.
   - **Summary:** `removeStrandLocked` deletes the identity records before the state save that persists the removal.
   - **Failed save:** if `SaveState` fails, or the add after `reclaimDeadNameLocked` fails (the launch, or `persist strand`), the strand stays in the saved `reed.json` with no identity record. It cannot be placed until it is added again.
   - **Precedent:** launch scripts are deleted in the same order today.
   - **Evidence:** `strand.go:505-506`, `:654-669`; reclaim at `strand.go:283-291`.

4. **LOW, design.** Location: `internal/tenting/tenting.go:957-958` with `internal/shuttleengine/tenter.go:189-190`.
   - **Summary:** a non-zero exit of the probe verb is misreported, for example when lym's root pre-run fails inside the tent or the verb is missing from an older `lym`.
   - **What `checkOf` says:** "the start's shell exited N", although no shell ran.
   - **What `checkStart` says:** it wraps the error through `refusedStart`, whose way forward is approving the config. That points the operator at the wrong fix.
   - **Evidence:** `tenting.go:906-908`, `:956-960`; `tenter.go:188-191`, `:203-205`.

I created no throwaway repository.

Tool calls:
1. `strand.go` add tail and `AddStrandUnless`, `lymtemp.ProcessRoot`, and `tenting.Confinement.Check`: these spans were not in my context. I needed them to trace the add and save failure paths, the creel directory's root and the probe lock.
