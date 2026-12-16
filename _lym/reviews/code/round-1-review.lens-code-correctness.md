```yaml
lens: code-correctness
outcome: reported
```

Task: trace every function and error path the diff adds or changes with concrete inputs (lens code-correctness).

## Traced list

| Function / branch | Case run | Result |
|---|---|---|
| `readIDRanges`, `IDFiles.Read` | missing file, malformed line, name and uid lines, no entry | correct |
| `identityAt` | n negative, n = count, unequal uid/gid counts | correct |
| `identityOfPeer` | new peer, held id, ranges used up, two first grants (`ramRoot.mu` serialises them) | correct |
| `identityOfPeer` | directory owned by the operator after a crash | wrong, F4 |
| `runIdentity.act`, `assume` | zero identity, two threads at once, a fork meanwhile | correct |
| `ramRoot.peer`, `makePassable`, `makeStores` | first call, second call, retry after failure | correct |
| `ownStores.makePeer` | existing directory, failed chown | correct; crash between mkdir and chown is F4 |
| `ramRoot.peers` | one peer with no usable identity | wrong, F4 |
| `sweep`, `removeAllBut`, `removeTree` | old layout, read-only directories, missing path | correct |
| `newRun`, `makeWorkDirs`, `handOver`, `empty`, `remove` | follow-up run, failure part way | correct |
| `runView`, `mountRunView` | probe with no binds | correct |
| `runView`, `mountRunView` | run named `deps` in own-user mode | wrong, F5 |
| `layOutTree` | whole tree, base tree, dependency stream | correct |
| `layOutTree` | reused kept build in own-user mode | wrong, F1 |
| `PrepareRunNamespace` EACCES skips, `readOnlyRemounts` bound case | unreachable mask, disk bind | correct |
| `ParseRunnerArgs` bind | empty name, no `=`, `=` in the source | correct |
| `bind`, `startInNamespaces`, `runnerAttributes` | separate and server identity | correct |
| `leaveSessionKeyring` | ENOSYS, EPERM, EDQUOT | correct |
| `trim`, `cacheItems`, `runningBinaries` | zero file id, several identities, ended process | correct |
| `pruneRevokedPeers`, `writtenPolicy` | missing, malformed, nil root, stray files | correct |
| `EnterOwnUser`, `mapOwnUserIDs`, `AwaitOwnUserIDs` | root, missing program, failed mapping, SIGTERM, starter killed | correct |
| `MountOwnUser` | unreadable binary, umask 077 | correct |
| `MountOwnUser` | host already has a tmpfs at `/srv/lf` | wrong, F2 |
| `OwnUserHomes` | HOME empty, `/`, relative, differing | correct |
| `farmOwnUserCommand`, `farmOwnUserEntered` | exits 3, 4 and 6, restart after the binary was replaced | correct |
| `installOwn`, `installRelease` | probe refused, server ending, decision none or current | correct |
| `storeRunningRelease`, own-user branch | machine already holds the lym, no release record | wrong, F3 |
| `trusted`, `running`, `hello`, `refusedHere`, `takeRepin` | no pin, own key, refused serial | correct |
| `takeOwn` | operator changes the pin while connected | wrong, F6 |
| `spawnOwnUserServer` | ready, exit 3, exit 4, timeout | correct |
| `spawnOwnUserServer` | exit 0 with nothing written | wrong, F7 |
| `startOwnUserServer` | no mode, serving off, unreadable record | correct |

## Findings

**F1. BLOCKING, design. `internal/farmserve/runsession.go`, `layOutTree` (reused branch, then `InitEmpty`).**
- **Summary:** a peer's run can make the own-user server overwrite a file of the operator's.
- **Trace:**
  1. A run with a build key leaves `.git/info/exclude` in its tree as a symlink to, say, `/home/<operator>/.ssh/authorized_keys`.
  2. `keepBuiltTree` copies the tree, `.git` and symlinks included, and the server keeps it.
  3. The next run with that key has the server copy it into the new tree as itself, keeping the link's target word for word.
  4. `InitEmpty` then calls `os.WriteFile(<commonDir>/info/exclude)`, which follows the link.
  5. The bytes written are `request.ExcludesFile` and `InfoExclude`, which the caller chooses.
- **Why it escapes:** the server is the operator's user and sees the unmasked home, so this breaks D6's "never reaches the serving user's keys, logins or repositories". `git init` also runs there over a `.git` the run wrote.
- **Contrast:** the tar path refuses any `.git` component; the kept-build path has no such check. In farm-user mode the server and run share a user.
- **Evidence:** `runsession.go` `layOutTree`; `buildstore.go` `layOut`, `keepBuiltTree`, `copyTree` (symlink case); `gitrepo/treestream.go:195-215`; `unpack.go` `treePath`. Found by reading, not driven.
- **Fix:** leave `.git` out of the kept copy and remove any `.git` after `layOut`, before `InitEmpty`. Add a regression row.

**F2. MEDIUM, design. `internal/farmserve/ownuser_linux.go`, `MountOwnUser` (the `mountTmpfs(FarmRAMRootDir)` call).**
- **Summary:** on a machine that already has the farm user's tmpfs at `/srv/lf`, own-user mode mounts no RAM root and still reports that it serves.
- **Trace:** `tmpfsMountedAt` scans `/proc/self/mountinfo`, which still lists the host's `/srv/lf` under the new `/srv` tmpfs. `mountTmpfs` then returns nil without mounting. The RAM root is a plain directory on the 1 MB `/srv` tmpfs, so free space stays under the floor.
- **Evidence:** `ramroot_linux.go:21-57`; `ownuser_linux.go` `ownUserMountSize`. In a private namespace I covered a `/srv` that held a `/srv/lf` tmpfs, and the covered mount stayed in `mountinfo`.
- **Fix:** mount the tmpfs unconditionally in `MountOwnUser`.

**F3. MEDIUM, design. `internal/farmserve/push.go`, `storeRunningRelease` (own-user branch).**
- **Summary:** an own-user machine that already holds a release's lym but no release record refuses that caller's runs until a newer release arrives.
- **Trace:** `Decide` returns `DecisionCurrent` when the lym matches and the plugin matches or is not installed. `Install` then returns nil without storing the release, so `running()` stays false. The Hello keeps `ReleaseRunning` 0 and the caller pushes again after each five-minute close.
- **Message:** the way forward, "free the install directory of whatever blocks the write", does not address this cause.
- **Evidence:** `push.go` `storeRunningRelease`; `lymrelease/decide.go`; `lymrelease/holds.go` `Holds`; `lymrelease/install.go` `Install`; `farmlisten/update.go` `report`.
- **Fix:** record the verified release when the machine is current, or serve the caller whose build equals the farm's.

**F4. MEDIUM, design. `internal/farmserve/ramroot.go`, `ramRoot.peers` and `makePeer`; `identity.go`, `identityOfPeer`.**
- **Summary:** one peer without a usable id stops the trimming of every peer's caches.
- **Trace:** `peer()` creates `peers/<name>` before `makePeer` can refuse for a used-up range. After that, `peers()` returns the error for the whole list, so `cacheItems` fails, and `pressure` and `trim` only warn. A stores directory outside the range, as after `/etc/subuid` changed, does the same.
- **Crash case:** a crash between `os.Mkdir(p.stores)` and the chown leaves the directory owned by the operator. That peer is then refused at every grant, and the message asks for a root removal of a directory the operator owns.
- **Evidence:** `ramroot.go` `peer`, `makePeer`, `peers`; `trim.go` `pressure`, `trim`.
- **Fix:** skip and warn about a peer with no identity in `peers()`, and take over an empty directory the server's own user owns.

**F5. LOW, design. `internal/farmserve/peerroot.go`, `newRun` and `runView`.**
- **Summary:** in own-user mode a run directory can be named `deps`, which collides with the shared cache of that name.
- **Trace:** names are four characters of `[a-z0-9]`. The caches lie outside `p.dir` in this mode, so the name is free there, and `mountRunView`'s second `Mkdir` of `deps` then fails the runner. The odds are 1 in 36^4 per grant.
- **Evidence:** `peerroot.go` `runNameLength`, `runView`; `namespace_linux.go` `mountRunView`; `lymdirs` `FarmDependencyRootName`.
- **Fix:** redraw a name that `sharedDirNames()` holds.

**F6. LOW, design. `internal/farmserve/release.go`, `takeOwn`.**
- **Summary:** after the operator runs the named `lym machine release trust` on the farm machine, a connected caller stays refused until its connection drops.
- **Trace:** the refusal is lifted only by `judgeAgain`, which runs on the store's signal. That signal comes only from `store` and `repin`, and an own-user server calls neither.
- **Evidence:** `release.go` `signal`, `store`, `repin`, `takeOwn`; `connection.go` `followRecords`, `judgeAgain`.
- **Fix:** close the connection after the retry span, or say in the message that the next connection lifts the refusal.

**F7. NIT, consistency. `internal/machinecli/farmserver.go`, the final error of `spawnOwnUserServer`.**
- **Summary:** a server that exits 0 before it serves and writes nothing, as after a SIGTERM during its start, yields `%w` of a nil error, which prints `%!w(<nil>)`.
- **Evidence:** `errors.Join(err, readErr)` with both nil.

## Tool calls

1. Read `gitrepo.InitEmpty`, `farmlisten` `report`, and the rest of `push.go`: the manifest lacked their bodies, and F1 and F3 depend on them.
2. Ran `unshare -rm` with stacked tmpfs mounts: the context could not say whether a covered mount stays in `mountinfo` (F2).
3. Read `unpack.go` and `gitrepo`'s `CommonDir`, `runChecked` and `CheckOutTree`: needed to see whether the tar path already refuses `.git` (F1).

I created no throwaway repository.
