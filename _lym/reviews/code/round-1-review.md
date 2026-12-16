---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/runsession.go#layOutTree
    summary: "In own-user mode a run can keep a build whose .git leads out of the tree, and the server's InitEmpty then writes caller-chosen bytes to a file of the operator's."
    fix: "Two edits. (1) In internal/farmserve/runsession.go layOutTree, after s.builds.layOut reports reused and before gitrepo.New(dir).InitEmpty, remove filepath.Join(dir, \".git\") with os.RemoveAll, which removes a symlink or gitfile itself, and return the error of a failed removal. InitEmpty then makes the repository anew, as it does for a tree that came as a tar. (2) In internal/farmserve/buildstore.go keepBuiltTree, leave the tree's top-level .git out of the copy, so a kept build never holds one; keep edit (1) all the same, since the run owns the kept copy. Cover it once: let TestBuildStoreKeepsALaterRunsTree in internal/farmserve/buildstore_test.go plant a .git/info/exclude symlink to a file outside the tree and assert that the kept build holds no .git. Unverified: whether a run of a kept build needs anything of the earlier .git; InitEmpty and a tar run need nothing of it."
  - id: F2
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/farmserve/peerroot.go#empty
    summary: "A live run of the same peer that holds a directory handle can redirect the own-user server's work in a reused run directory or a kept build, so the server reads, overwrites or gives away the operator's files."
    fix: "Two edits, both for an identity of the run's own. (1) In internal/farmserve/peerroot.go runDir.empty, when d.peer.as.separate(), remove d.path whole and make it again with os.Mkdir(d.path, 0o700) before makeWorkDirs, in place of emptyDir. A handle an earlier run passed on then names a removed directory, and no process reaches the new one before handOver. Its parent belongs to the server, so the path itself cannot be swapped. (2) In internal/farmserve/buildstore.go, have copyTree and copyFile read the source through an os.Root. First refuse a src that os.Lstat does not report as a directory, since os.OpenRoot follows a symlink there; then open os.OpenRoot(src), walk root.FS() from \".\", and use root.Readlink and root.OpenFile with O_RDONLY|O_NONBLOCK. Copy only when Stat of the opened handle says it is a regular file, and take mode and time from that handle. copyTree serves keepBuiltTree too, which the same reading suits. Go 1.26, which go.mod names, has these os.Root methods."
  - id: F3
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/farmserve/ownuser_linux.go#EnterOwnUser
    summary: "The first own-user process re-execs itself after a release and the new image starts children without proc.ReapInheritedChildren, against PATTERN-child-processes."
    fix: "Call reapReplacedImageChildren(), which internal/farmserve/serve.go declares in the same package and which wraps proc.ReapInheritedChildren, at the top of EnterOwnUser, before cmd.Start and the newuidmap and newgidmap starts. A first start has no child, so the call finds none there. Say in EnterOwnUser's doc comment that a process restarted as the installed lym waits on the children its earlier image left."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/ownuser_linux.go#MountOwnUser
    summary: "Where the host already has a tmpfs at /srv/lf, as on a farm-user machine, own-user mode mounts no RAM root and leaves runs the 1 MB tmpfs over /srv."
    fix: "In MountOwnUser replace the mountTmpfs(lymdirs.FarmRAMRootDir, ramSize) call with an unconditional syscall.Mount of a tmpfs there, with MS_NOSUID|MS_NODEV and the options size=<ramSize>,mode=0755. mountTmpfs skips the mount because tmpfsMountedAt finds the covered host mount, which /proc/self/mountinfo still lists under the new /srv tmpfs. Keep mountTmpfs as it is for openRAMRoot, which must find the new mount and keep it."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/push.go#storeRunningRelease
    summary: "An own-user machine that holds a release's lym but no record of that release refuses the caller every run, with a way forward that does not address the cause."
    fix: "Record the release instead of refusing. In internal/farmserve/ownrelease.go installRelease, once the installed lym hashes to the manifest's LymSHA256 and lymrelease.Decide gives DecisionCurrent, write the release when lymrelease.ReadRelease of machine.Dirs.ReleaseDir() holds another or none: take lock.AcquireWriteLock on lymdirs.ReleaseInstallLockName in that directory, decide again under it, and call lymrelease.WriteRelease(dir, release.signed, tar) with the tar opened from release.tarPath. lymrelease.Install returns nil for DecisionCurrent and stores nothing, so running() otherwise stays false. Then drop the records-no-release error in storeRunningRelease, which nothing reaches. Add a row to TestOwnUserFarmInstallsAReleaseAsItsMachineDoes whose installed lym is the release's already and that asserts Hello's ReleaseRunning."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/ramroot.go#peers
    summary: "One peer without a usable subordinate id stops the trim of every peer's caches, and a crash between mkdir and chown leaves a peer refused for good."
    fix: "In ramRoot.peers, warn about a peer whose identityOfPeer fails and leave that peer out, in place of returning the error. In ownStores.makePeer, close the crash window: when p.stores exists, belongs to os.Getuid() and is empty, remove it with os.Remove before identityOfPeer runs, so the peer gets an id as a new one does. A directory of the server's own user is one whose chown never ran, since every finished one belongs to a subordinate id. Extend TestEachPeerKeepsAnIdentityOfItsOwn or a ramroot test with a peers() call over one good and one unusable directory."
  - id: F7
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: docs/gate-farm.md:396
    summary: "The guide's dependency section still says the farm's RAM root holds the caches that every run shares."
    fix: "In the paragraph on the dependency kinds, say that the farm keeps each peer's shared caches in a directory of that peer's: peers/<peer>/ in the RAM root, and stores/<peer>/ under farm-own-user for a machine that serves as the operator's own user. Say that gomodcache, nugetpackages and deps/<kind> lie there. Correct the uv-lock and npm-lock sentences above it that say in its RAM root the same way."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/farmserve/release.go#hello
    summary: "An own-user farm that trusts its own key names no pin machine, so the caller prints a down cause with an empty machine name."
    fix: "In releaseStore.hello, when s.machine is set and pin.Machine is empty, set hello.ReleasePinMachine to hello.Machine, which dialer.serve in internal/farmserve/dial.go fills before it calls hello. Leave the listener's text as it is: beside the repin it names lym machine release trust, which works against an own-user farm."
  - id: F9
    severity: LOW
    class: consistency
    origin: handler
    location: internal/farmserve/ownrelease.go#refusedHere
    summary: "refusedHere promises a way forward, but returns Decide's bare cause for a machine that signs releases, trusts no key, holds a newer release or refused this one."
    fix: "In refusedHere append a way forward to verdict.Cause unless the cause already holds one, as lymrelease.DevBuildCause does. For DecisionRefused and an older serial use: deploy a newer signed lym. For a machine that signs releases itself use: deploy the new lym on the farm's machine, then end the farm server and run lym machine start there. Decide returns DecisionNone for several causes, so tell them apart with lymrelease.Trusted(machine.Dirs) and its Own field."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/release.go#takeOwn
    summary: "Once the operator does what takeOwn's refusal asks on the farm's machine, a connected caller stays refused until its connection happens to end."
    fix: "Add to takeOwn's refusal that the refusal lifts at this caller's next connection, and have the own-user branch close the connection after the retry span: in connection.refuseForKey, when c.dialer.updates.opts.OwnUser is not nil, call c.closeAt(c.dialer.opts.Now().Add(updateRetryAfter)). followRecords never judges again here, since only store and repin signal it and an own-user server calls neither."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/farmserve/provision.go#toolBelowFloor
    summary: "An own-user server still tells the operator to run the farm user's setup script or lym gate farm pair, which do nothing for it."
    fix: "Give the messages an own-user form, as peers.go admit does. In toolBelowFloor and the lacking-packages warning of provision, name installing or upgrading the package as root on that machine, then ending the server and running lym machine start. machine holds no mode, so add a field for it that serveStored sets from opts.OwnUser. In serve.go prepareRAMRoot, name lym machine start in place of the setup script when opts.OwnUser is not nil."
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/farmserve/language.go:21
    summary: "Comments of the language seam and the lymdirs package doc still describe caches in the RAM root that every run shares."
    fix: "In internal/farmserve/language.go, golang.go, the dependencies.go header and connection.go answerLease's comment, name root as the directory of one peer's caches, which that peer's runs share. In internal/lymdirs/doc.go line 30, say the memory directory holds one directory per peer with that peer's runs and caches, and add OwnFarmInstallDirName and OwnFarmToolchainDirName to the names under the per-user state directory."
  - id: F13
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/peerroot.go#newRun
    summary: "In own-user mode a run directory may draw the name deps, which its view already gives to a shared cache, and that run's runner then fails."
    fix: "In newRun, draw again when slices.Contains(sharedDirNames(), name.String()), before os.Mkdir."
  - id: F14
    severity: NIT
    class: consistency
    origin: lens:code-correctness
    location: internal/machinecli/farmserver.go#spawnOwnUserServer
    summary: "A farm server that exits 0 before it serves and writes nothing is reported with a formatted nil error."
    fix: "In the branch for an empty written part, build the message without %w when errors.Join(err, readErr) is nil: the farm server ended before it served and wrote nothing; way forward: run lym machine start again."
---

The diff builds every part of D6, and the confinement of a run's own processes holds.
`lym gate test ./internal/farmserve --tier 1` with a filter on the own-user, namespace and RAM root tests passed on this host, with none skipped.
The gap is in the server.
It works with the operator's rights on files a run has written, outside the caches that `runIdentity.act` covers.

### [BLOCKING] A kept build's `.git` leads the server to the operator's files

**Location:** `internal/farmserve/runsession.go`, `layOutTree`

**Issue:** `keepBuiltTree` copies the run's tree with its `.git` and its symlinks as they read.
`layOut` copies that build into the next run's tree as the server.
`InitEmpty` then runs `git init` there and writes `info/exclude` with `os.WriteFile`, which follows a symlink.
The bytes are the request's exclude lines, which the caller chooses.
A run that leaves `.git/info/exclude` as a link to `~/.ssh/authorized_keys` so has the own-user server write that file.
A `.git` file that names a repository of the operator's leads there too.
This breaks D6's "A peer's run never reaches the serving user's keys, logins or repositories".
It needs no race and one slot.
A tree that comes as a tar is safe, since its unpack refuses a `.git` component.
Found by reading the whole path, not driven.

### [BLOCKING] A live run of the peer can redirect the server's work

**Location:** `internal/farmserve/peerroot.go`, `empty`; also `handOver`, and `copyTree` in `internal/farmserve/buildstore.go`

**Issue:** two runs of one peer share its caches, so one can pass the other an open directory handle over a unix socket there.
The run's seccomp filter refuses no unix socket.
A handle on a lease's run directory outlives that run, because `empty` keeps the directory for the lease's next run.
A handle inside a kept build outlives it as well.
The live run has the peer's id, so it can change what that id owns while the server works there with the operator's id and `CAP_CHOWN` and `CAP_DAC_OVERRIDE`:

- `copyTree` lists a directory and then opens each file by path.
  A file replaced by a link to a 0600 file of the operator's is copied into the run's tree, and `handOver` gives it to the run.
- `ownTree` gives the run directory away before it walks what lies in it.
  A child replaced by a link has the server list the link's target and change the owner of the files there.
- `makeWorkDirs` gives the temporary directory away at once, and git later writes `checkout-index` in it by path.

It needs a peer approved for two slots or more.
Found by reading, not driven.

### [BLOCKING] The restarted first process does not reap inherited children

**Location:** `internal/farmserve/ownuser_linux.go`, `EnterOwnUser`

**Issue:** `farmOwnUserCommand` replaces its process through `syscall.Exec` after a release, and the new image starts children at once.
`PATTERN-child-processes` says "a process that re-execs itself calls `proc.ReapInheritedChildren` before it starts a child".
No zombie follows today, since the earlier image waited on each child it started.
The severity is that of a listed constraint, not of the effect.

### [MEDIUM] No RAM root where the host mounts one already

**Location:** `internal/farmserve/ownuser_linux.go`, `MountOwnUser`

**Issue:** `tmpfsMountedAt` reads the mount table, which still lists the host's `/srv/lf` after a tmpfs covers `/srv`.
`mountTmpfs` so mounts nothing.
The RAM root is then a directory on the 1 MB tmpfs over `/srv`, and its free space stays under the floor a grant needs.
The server still says that it serves.

### [MEDIUM] A machine that holds the release unrecorded refuses its caller

**Location:** `internal/farmserve/push.go`, `storeRunningRelease`

**Issue:** `lymrelease.Install` returns nil and stores nothing when `Decide` finds the release current.
`running()` then stays false, and the caller is refused runs and pushes again after each retry span.
The refusal's way forward is to free the install directory, which changes nothing.

### [MEDIUM] One unusable peer directory stops every trim

**Location:** `internal/farmserve/ramroot.go`, `peers` and `makePeer`

**Issue:** `peers` returns the first identity error for the whole list, so `cacheItems` fails and both `pressure` and `trim` only warn.
All peers' caches then grow past their bound.
A used-up range or a changed `/etc/subuid` causes it.
So does a server that died between making a peer's directory and giving it away.
That peer is also refused at every grant, and told to remove the directory as root although the operator owns it.

### [MEDIUM] The guide still describes shared caches in the RAM root

**Location:** `docs/gate-farm.md:396`

**Issue:** the dependency section says "the farm's RAM root holds the shared cache the run reads", and places `gomodcache`, `nugetpackages` and `deps/<kind>` there.
They now lie per peer, and on disk in own-user mode.

### [LOW] The Hello names no machine for an own key

**Location:** `internal/farmserve/release.go`, `hello`

**Issue:** `trusted` returns a pin with no machine name for a machine that trusts its own key.
The listener's down cause then reads "of machine  and".

### [LOW] Release refusals without a way forward

**Location:** `internal/farmserve/ownrelease.go`, `refusedHere`

**Issue:** the function's comment says it returns the cause "with the way forward".
For most decisions it returns `verdict.Cause`, such as "this machine signs releases with the trusted key, so it installs none", which names none.
The caller is refused runs with that text.

### [LOW] A changed trust does not reach a connected caller

**Location:** `internal/farmserve/release.go`, `takeOwn`

**Issue:** the refusal asks the operator to change the trusted key.
Only `store` and `repin` signal a new judgment, and an own-user server calls neither, so the refusal outlasts the fix until the connection ends.

### [LOW] Farm-user steps in an own-user server's messages

**Location:** `internal/farmserve/provision.go`, `toolBelowFloor` and `provision`; `internal/farmserve/serve.go`, `prepareRAMRoot`

**Issue:** these messages name the setup script or `lym gate farm pair`.
An own-user machine has no such script, and `lym machine start` starts its server.

### [LOW] Comments on the old cache layout

**Location:** `internal/farmserve/language.go:21`, `internal/lymdirs/doc.go:30`

**Issue:** the seam's comments call `root` the RAM root and its caches shared by every run.
Callers now pass one peer's caches.
The `lymdirs` package doc gives the old layout and leaves out the own-user directories.

### [NIT] A run directory can be named `deps`

**Location:** `internal/farmserve/peerroot.go`, `newRun`

**Issue:** in own-user mode the caches lie elsewhere, so the name is free in the peer's directory and taken in the run's view.
The odds are one in 36^4 a grant.

### [NIT] A nil error in a start's report

**Location:** `internal/machinecli/farmserver.go`, `spawnOwnUserServer`

**Issue:** a server that exits 0 before it serves, as after a SIGTERM during its start, and writes nothing yields `%!w(<nil>)` in the detail.

## Rejected

- The listener's way forward `lym gate farm start --repin` fails against an own-user farm (part of `code-affected-set` F4): the same sentence names `lym machine release trust`, which works, and the farm's log says why it ignored the repin.
- The `home-file` row of `TestOwnUserServerConfinesAPeersRun` would pass without the mask, since the test's temporary directory is closed to other users: the `account-home` row pins the mask, because it wants the home listed as empty.
- `lym machine start` reports `running` for a server that still runs its start probes: the window lasts seconds, and the first start reports its own failure.
- The start logs of a revoked peer stay under the farm user's install directory: the start script writes them, and D6 names pairings, run trees and stores.
- Peers share the toolchain directories: D6 makes the toolchain parent readable by every user.
