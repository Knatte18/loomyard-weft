```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff; list of cases first, then findings, then tool calls.

## Cases run (function or branch: case → verdict)

- `buildvcs.StampFlags`, `identityOf`, `Running`: empty revision; `vcs.modified` with no revision → correct
- `gitrepo.WriteWorktreeTar`/`writeTarEntry`: deleted file, gitlink, merge stages → correct; tracked dir replaced by a symlink → **F8**
- `gitrepo.ExcludePatterns`, `InitEmpty`: unset key, relative path → correct; info and global patterns that conflict → **F7**
- `gaterun.RunAttempt`: zero commands, prebuild timeout, shell start failure, cancel between commands, crash signal, `PrebuildLym` build flags → correct
- `farmwire.runWriter`, `Mux.Unregister` → correct
- `farmserve.scheduler`: priority order, 0 or oversized slot count, cancel racing a grant, failing `freeMB` → correct
- `connection` lease/start/cancel/answer/disconnect: cancel before the answer, `newRun` failure, undecodable start → correct
- `spool`: create failure, close during a read, receive after close → correct
- `unpackTar`/`writeEntry`: `..`, `.git`, symlink parent, duplicate path → correct
- `runSession`: runner start failure, overdue, cancel, escaped fd holder → correct
- `RunRunner`/`runRequest`/`replaceEnv`: closed input, no `go`, bad JSON → correct
- `openRAMRoot`, `sweep`, `mountTmpfs`, `watchFreeSpace` → correct
- `lymfarm main`: unknown mode, flags → correct
- `farmlisten` `hold`/`drop`/`control`: second farm → **F9**
- `hub.lease`, `forget`, `relay.start`/`cancel`/`receive`: overflow, lost farm, cancelled ctx → correct; large run request → **F1**
- `relay.end`: empty body → **F10**
- `listenSocket`, `serveClient`, `relayTree`, `drainWhen`, `admit`/`leave`/`uploaded`: drain mid-upload, closed client, wrong version → correct
- `gateslot.RequestFarmLease`, `FarmLease.Run`: refusal, ctx end, tree error → correct; farm lost mid-upload → **F3**
- `farmRunRequest`, `farmEnv`, `pathOnFarm`: root itself, outside dir → correct
- `worktreeTree.Identity`: globally ignored file → **F6**
- `runFarmAttempt`, `noVerdictResult`, `finishTierRun`: deadline, low space, refusal, stray → correct
- `acquireFarm`: wait under a capped call → **F4**
- `runFarm`/`runGreenAware`: fallback → **F5**; `rerunAfterFarm`: slot wait → **F11**; crash, shortage and pressure marks → correct
- `farmStatus`/`farmDownReason`: other-protocol farm → **F2**
- `ensureFarmListener`, `startFarmListener`, `awaitListenerDrain`, `listenerDrainCause`, `runReport`, `runStatus` → correct

## Findings

**F1. MEDIUM, design** — `internal/farmlisten/relay.go` (`upload`), `internal/gatecli/farmattempt.go` (`farmRunRequest`)
`FrameRunStart` is a single frame capped at 64 KiB, and the request repeats the caller's whole environment in every command. A many-invocation tier or a large environment or exclude list fails at `Send`. This session's environment is 6 KB, so about 10 invocations reach the cap. The listener answers "lost", so every such call writes a no-verdict record and reruns locally. It is never reported as a pre-run cause, and no size check exists on the caller.
Evidence: `farmwire/conn.go` `Send` refuses a body over `MaxFrameBytes`; `farmattempt.go` sets `Env: sentEnv` on each `TierCommand`; `relay.upload` sends the marshalled request in one frame.

**F2. MEDIUM, design** — `internal/gatecli/farm.go` (`farmDownReason`)
A held farm whose protocol differs shows `up: true`, with slots and no reason, although every lease on it is refused. The way forward (paste a fresh pair command) never appears in `lym gate status`.
Evidence: `farmDownReason` never reads `record.Farms[0].Protocol`; `farmlisten/relay.go` `newRelay` refuses on it; `gatecli/doc.go` says `up` "says whether the farm takes runs".

**F3. LOW, design** — `internal/gateslot/farmlease.go` (`FarmLease.Run`)
A farm connection lost while the tree is still uploading comes back as a no-verdict attempt, not a pre-run fallback. The listener sends `FrameRunCancel`, and `err != nil && !end.lost` then drops the send error and returns `(false, nil)`. D17 lists a failed tree send as pre-run, and the farm starts no runner before the tree ends. A no-verdict record is written for a run that never started.
Evidence: `farmlease.go` final switch; `farmlisten/socket.go` calls `client.finish(nil)` when `relay.start` fails.

**F4. LOW, design** — `internal/gatecli/farmroute.go` (`acquireFarm`)
A farm queue wait reports `phaseSlots`. A capped call then answers "no gate slot is free yet … held by <local holders, or nothing>" with `slot_free: false`, naming the wrong machine's holders.
Evidence: `detachfront.go` `answerRunGoing` reads the local `pool.Holders()` for any `phaseSlots`.

**F5. LOW, design** — `internal/gatecli/farmroute.go` (`runFarm`), `run.go` (`runGreenAware`)
On a fallback (failed tree send, drain, local reason), `runFarm` has already reported the running phase and called `observer.Started(run.number)`. `runWithSlots` then calls both again, so the observer sees one tier start twice, and the phase says running while it still waits for local slots.

**F6. LOW, design** — `internal/gatecli/farmattempt.go` (`worktreeTree.Identity`)
`Modified` comes from `WorktreeChangedFiles`, which honours `.gitignore` and `info/exclude` but not `core.excludesFile`. A clean worktree holding a globally ignored file stamps `vcs.modified=true` on the farm, while a local build says false.
Evidence: `gitrepo/worktree.go` `worktreeStatus` sets `wt.Excludes` from the git dir's `info/exclude` only.

**F7. LOW, design** — `internal/farmserve/runsession.go` (`layOutTree`)
`slices.Concat(InfoExclude, ExcludesFile)` puts the global patterns after the info patterns in one file, where later lines win. This inverts git's precedence. With global `*.log` and info `!keep.log`, `keep.log` is visible locally and ignored on the farm, so the stray check and git-reading tests differ.

**F8. LOW, design** — `internal/gitrepo/treestream.go` (`writeTarEntry`)
When a tracked directory has been replaced by a symlink, `ls-files` lists both the link and the old `dir/file`. `Lstat` follows the parent link, so both go into the tar. `unpackTar` refuses "runs through a symlink", so every farm run of that worktree is a no-verdict plus a local rerun.

**F9. LOW, design** — `internal/farmlisten/accept.go` (`hold`)
A refused second farm completed its handshake, so it redials after one second with no backoff, indefinitely. Each dial logs a Warn and rewrites the state record. `Refused` is also never cleared once the held farm leaves, so status keeps showing it.
Evidence: `farmserve/doc.go`: a lost connection is redialled at once, never within a second of the previous dial.

**F10. LOW, design** — `internal/farmlisten/relay.go` (`end`)
The farm's normal "no result" end is an empty body. `end` treats it as a decode failure (a misleading Warn) and calls `close()`, which discards the output still buffered. The no-verdict attempt's log loses its tail, which is the part that would explain it.

**F11. LOW, design** — `internal/gatecli/farmroute.go` (`rerunAfterFarm`), `run.go` (`report`)
The rerun waits for local slots of its own, but `report` replaces a `Rerun` record's wait with `record.Start` on the premise that the first record holds the slot wait. Here the first record holds only the farm wait, so the local wait appears in no record or `lym gate report` total.

## Tool calls (3)

1. `priority.go`, `WorktreeChangedFiles`, the listener spawn lines and `greenCommandBudget`: priority numbering and the status reader were not in context.
2. `worktreeStatus` and `env | wc -c`: which excludes the status honours, and a real environment size for F1.
3. `detachfront.go` `answerRunGoing`: how a `phaseSlots` wait is reported to the caller.
