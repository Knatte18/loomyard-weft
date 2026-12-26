---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: "lens:code-correctness"
    location: lymnet/farmserve/diskroot.go:267
    summary: "An ordered clean-up that starts with no run on disk can remove Go build cache files from under a run granted while it works"
    fix: "Have `diskRoot.clean` take the reader of the oldest grant, `oldest func() time.Time`, in place of the time read once in `keepRoots` (rootkeeping.go:91-96), which passes a closure over `s.sched.use(s.sched.disk)`. Hand that reader on to `storageRoot.removeItems` and `removeUnused` as an extra parameter that the other callers (`removeLeastRecentlyUsed`, `trimUnused`, `giveBack`) pass as nil. In `removeUnused`, under `r.uses`, read it before the `usedSince` check, and when it is not zero lower the item's `keepSince` to that time less `buildCacheMarkInterval` if that is earlier. A grant is among the scheduler's holders before `useDependencies` takes `uses`, and no code takes `uses` while it holds the scheduler's lock, so the order is safe. At the end of `clean`, set `carried` and drop the hubs from `r.left` only when the reader still returns zero. Change the call in diskroot_test.go to pass a function."
  - id: F2
    severity: MEDIUM
    class: design
    origin: "lens:code-correctness"
    location: lymnet/farmserve/language.go:325
    summary: "What the cache already holds of a dependency reported missing is never marked used, so a clean-up or live trim beside the run can remove it while the run uses it"
    fix: "In `useDependencies` mark every dependency of `wanted`, also those in `missing`: drop the `missing` parameter and its skip from `markHeldDependenciesUsed`, rename it to `markDependenciesUsed` and correct its doc. Have `uvLockDependencies.markUsed` (python.go) and `npmLockDependencies.markUsed` (node.go) mark through `markPathsUsed`, which leaves out a path that does not exist, so a missing file logs no warning. In `installFile` (dependencies.go:131), when `name` exists already, set its modification time to now with `root.Chtimes` before returning, since the run that sent it is about to use it; a failure is logged and does not fail the install. In `TestMarkHeldDependenciesUsed` (language_test.go) the row's second dependency then has its present file marked too: rename the test to say so and assert it. Unverified: that the changed test still fails once the marking is broken."
  - id: F3
    severity: MEDIUM
    class: design
    origin: "lens:code-correctness"
    location: lymnet/farmserve/golang.go:94
    summary: "A Go module name with an unclosed `[`, which a peer may send, makes `filepath.Glob` fail and the panic ends the farm server with every peer's runs"
    fix: "In `goSumDependencies.markUsed` replace the glob and its panic with fixed names: for each suffix of `farmlang.ModuleFileSuffixes()` add the path of `farmlang.ModuleDownloadDir`/stem+suffix below `cache`, then the extracted module's directory, and hand them to `markPathsUsed`, which leaves out a path that does not exist. Drop the comment on pattern characters, and say in the doc that it marks each file of the version that travels to a farm. `ModuleCacheFile` bars only an exclamation mark, a backslash and an invalid path, so the name is outside data that may hold a bracket or a star."
  - id: F4
    severity: MEDIUM
    class: design
    origin: handler
    location: lymnet/farmserve/peerroot.go:159
    summary: "A run directory that holds a read-only directory is not removed when its lease ends, so on disk a hub's files outlive the one-day limit until the server restarts"
    fix: "In `runDir.remove` return `removeTree(d.path)` when `d.peer.as.separate()` is false, and keep `os.RemoveAll` otherwise. In `emptyDir` (buildstore.go:225) remove each entry with `removeTree`, so a follow-up run's directory is emptied too. `emptyDir` is reached only for a run of the server's own user and for a tree the server itself laid out. Keep `os.RemoveAll` for a separate identity: that server holds the capability to remove such a directory, and a chmod by path there could follow a link another run of the peer plants."
  - id: F5
    severity: MEDIUM
    class: design
    origin: handler
    location: lymnet/farmserve/rootkeeping.go:128
    summary: "`removePeer` holds the root's `mu` while it deletes all a dropped peer left, and every disk grant takes `mu` in `peer`, so grants of the other peers wait for a walk of that peer's whole cache"
    fix: "In `storageRoot.removePeer` hold `r.mu` only to drop the peer from `r.ready` and to rename `p.stores` and `p.dir` into a new directory made with `os.MkdirTemp(r.dir, \"gone-\")`; rename one path when both are the same, and skip one that does not exist. Release `mu`, then remove that directory with `removeTree`. A crash in between leaves it below `r.dir`, where the start's `sweep` removes everything but the peers' and stores' directories."
  - id: F6
    severity: MEDIUM
    class: design
    origin: handler
    location: lymnet/farmserve/diskroot.go:328
    summary: "`lym peer disk-root empty` given during a run leaves all that run used or wrote after the order, though the docs and the verb's note say it goes once the run has ended"
    fix: "Have the clean-up that carries out a new order of a running server remove everything last used before the clean-up itself. Add a field `settled bool` beside `carried`, set where `clean` sets `carried`. In `clean`, while `facts` is held, when `r.settled` and `orders.emptyBefore.After(r.carried.emptyBefore)`, pass `cleanBefore` a copy of `orders` whose `emptyBefore` is `now`; still store the unchanged `orders` in `tried` and `carried`. The oldest run's limit in `cleanBefore` keeps what a run under way may use. The first clean-up of a server must go on using the order's own time, since `carried` is not kept over a restart and an old order would otherwise empty the root at each start. Correct the doc of `DiskRootSettings.EmptyBefore` (peerengine/diskroot.go) to match."
  - id: F7
    severity: MEDIUM
    class: design
    origin: handler
    location: lymnet/farmserve/diskroot.go:128
    summary: "One peer whose caches cannot be listed stops every trim of the disk root for all peers, and a clean-up then measures the root without that peer's files, so the bound no longer holds"
    fix: "In `diskRoot.trimUnused` list peer by peer as `clean` does, through `r.peers()` and `p.cacheItems()`, warn about and skip a peer that fails, and mark `inUse` from `runningBinaries()`. In both `trimUnused` and `clean` add to the held bytes what a skipped peer holds: inside `p.as.act`, the sum of `bytesBelow` over each of `keptDirNames()` below `p.stores`, and below `p.dir` when that is another directory. `bytesBelow` already passes over what it cannot read. Put the listing in one method that both use, since they are its two call sites. A command of a run can cause this with one directory of mode 000 in a cache it writes."
  - id: F8
    severity: MEDIUM
    class: scope
    origin: "lens:code-scope"
    location: lymnet/farmserve/connection.go:565
    summary: "A lease request of an older hub gets the RAM root and nothing says so, though the board entry's point 8 asks that an older hub's case is said too"
    fix: "In `queueLease`, before `request.Storage` is overwritten, log with `netlog.Info` when it is empty: name the peer and `c.served.hub`, and say that the caller's build names no storage, so its files lie in the RAM root. The older caller cannot print it, so the farm's log is the place. State it in the farmserve package doc's section on the two roots."
  - id: F9
    severity: MEDIUM
    class: decision
    origin: "lens:code-affected-set"
    location: lymnet/farmserve/rootkeeping.go:80
    summary: "Once the machine loses its farm role its server is stopped, and all disk clean-up runs inside that server, so what the peers left stays on disk without limit"
    fix: "Leave the code in place and defer to the run's parent, who picks one of two. Accept the gap: `docs/gate-farm.md`, under Disk or RAM, then says that the files stay once the farm role goes, and names removing the `disk` directory below the install directory as the step. Or build it: the server is stopped only after its disk root is empty. `serverKeeper.act` (serverkeeper.go:194-197) stops the server as soon as the record farms for no sender, and `stopEntryServer` waits one minute for it to end (entry.go:28), so emptying a large root during the stop would run past that bound. The keeper would therefore need to learn from the status record that the root is empty before it takes `stepStop`."
  - id: F10
    severity: LOW
    class: design
    origin: "lens:code-correctness"
    location: lymnet/farmserve/trim.go:424
    summary: "A clean-up or live trim beside a run can remove a wheel that another, just marked Python marker lists, and that marker then reports the package held with its wheel gone"
    fix: "Have `uvLockDependencies.markUsed` (python.go) also mark the wheels its marker lists, read through `heldWheelsItem`, with `markPathsUsed`. In the `itemHeldParts` case of `removeItem` leave a part in place when `item.keepSince` is set and `usedSince(part, item.keepSince)` holds. Both run under `storageRoot.uses`, so a grant's mark is seen. A wheel a new marker lists but the cache holds already is covered by the change F2 makes to `installFile`."
  - id: F11
    severity: LOW
    class: design
    origin: "lens:code-correctness"
    location: lymnet/farmserve/connection.go:589
    summary: "A request that waited in the queue is still granted on disk after the operator turned disk off"
    fix: "In `answerLease`, inside the `answer.Granted` block after the `admit` check, compare `c.served.storageFor(request.Storage)` with `request.Storage`. When disk is no longer allowed, release the slots with `c.served.sched.release` and queue the request again through `c.queueLease(request, run)`, then return: `queueLease` picks the RAM root and the scheduler weighs it. The run is still in `c.runs`, so a cancel meanwhile is handled as for any queued request."
  - id: F12
    severity: LOW
    class: design
    origin: "lens:code-correctness"
    location: lymnet/farmserve/prune.go:63
    summary: "`pruneIdentities` drops a peer's identity even when a root still holds its files or the disk root did not open, and the leftover is then listed under another peer's identity and fails"
    fix: "Give `pruneIdentities` the `farmRoots` in place of `own`. Return without removing anything when `roots.disk` is nil, since its directory may still hold such files. Keep the identity of each name that `peerNames` of any root in `roots.all()` still lists, and of every name when a listing fails. Change the call in serve.go:269 to match."
  - id: F13
    severity: LOW
    class: design
    origin: "lens:code-correctness"
    location: lymnet/farmserve/rootkeeping.go:101
    summary: "A RAM root whose listing failed counts as emptied, so its memory is not given back until another run there has ended"
    fix: "Have `giveBack` report whether it listed the root, and set `ramEmptied = ended` in `keepRoots` only when it did, so the next look a minute later tries again."
  - id: F14
    severity: LOW
    class: design
    origin: "lens:code-correctness"
    location: lymnet/farmserve/diskroot.go:259
    summary: "`orders != r.tried` compares times with their location pointers, so an order written in another time zone looks new at each look and the whole disk root is walked every minute beside a run"
    fix: "Return `settings.EmptyBefore.UTC()` as `emptyBefore` in `orders()`, which gives every decoded value the same location, so that the comparison of two `diskOrders` holds."
  - id: F15
    severity: LOW
    class: decision
    origin: "lens:code-scope"
    location: lymnet/peerengine/windowssetup.go:118
    summary: "The board entry asks to update the setup scripts with the docs, and the diff changes none of them"
    fix: "Leave the scripts as they are and defer to the run's parent, who picks one of two. Accept no change: a tmpfs takes memory only for its files, the RAM root must stay large enough for a `ram` hub, and a changed Windows script raises `WindowsSetupRevision`, so every farm machine would have to run it again. Or update the script's comments at lines 107 and 118, so they name the disk root in the install directory and say which hubs the RAM root serves, with that rise of the revision."
  - id: F16
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: lymnet/netdirs/farmnames.go:100
    summary: "Docs and one help text the change made stale still say that a run's files, tree stores and kept builds lie in the RAM root, or that no trim runs beside a run"
    fix: "Say `in either of the farm's roots` for the run directory names, `FarmTreeStoreDirName` and `FarmBuildStoreDirName` in lymnet/netdirs/farmnames.go and their mirrors in internal/lymdirs/dirs.go. Have `FarmRAMRootDir` in both files say it holds the files of hubs on `ram` and is where every run sees its files. In lymnet/farmserve: `MountSteps.View` (launch.go:42) says `of the farm's roots`; `markHeld` (treestore.go:172) says `a full root`; `treeStoreItems` (treestore.go:188) says the last use is the hub's latest grant or the latest tree listed; the `markUsed` docs in python.go and node.go lose the sentence on no trim running meanwhile. `Leave` (lymnet/peerengine/block.go:42) names the disk root settings among what stays. The `ram-root` help (internal/peercli/cli.go:267-270) says the root serves the hubs whose `gate.farm.storage` is `ram`, and every hub while the machine allows no disk."
  - id: F17
    severity: LOW
    class: consistency
    origin: "lens:code-affected-set"
    location: lymnet/farmserve/identity.go:115
    summary: "`identityOfPeer`'s doc and its refusal say the directory holds the peer's caches, but it is now the empty record of the peer's id"
    fix: "Describe `dir` in the doc as the directory whose owner records the peer's id, beside every other peer's. In the refusal replace `which holds caches alone` with words that say the directory only records the peer's id. In the two wrapped errors replace `a peer's caches` and `the peers' caches` with `a peer's identity` and `the peers' identities`."
  - id: F18
    severity: NIT
    class: design
    origin: "lens:code-correctness"
    location: internal/gatecli/farmattempt.go:83
    summary: "The note says the machine allows its farm no disk also when the farm's disk root failed to open"
    fix: "Word the last return of `farmStorageNote` so it fits both causes, such as `runs in the RAM of <machine>, whose farm keeps no files on disk now`, and change the expected part of the note in `TestFarmTierRun` (farmattempt_test.go) to match."
  - id: F19
    severity: NIT
    class: scope
    origin: "lens:code-scope"
    location: lymnet/farmserve/runner_integration_linux_test.go:178
    summary: "Two subtests had their local `ramRoot` renamed `storageRoot`, which no change asks for and which shadows the package's type of that name"
    fix: "Restore the name `ramRoot` for the local variable in `ACommandGetsTheRunsEnvironmentOverTheSentOne` and `TwoRunsUnderOneRAMRootShareTheBuildCache`."
---

The two roots are kept apart, and grants weigh the disk root without walking it.
What remains is mostly in the clean-up of the disk root: when it runs beside runs, and what it leaves behind.
Every finding rests on reading the code; this review ran no test.

### [MEDIUM] An ordered clean-up can take build files from a run granted meanwhile

**Location:** `lymnet/farmserve/diskroot.go:267`

**Issue:** `keepRoots` reads the oldest grant once and then cleans without holding disk grants, as a full trim does.
Under an `empty` order, `off` or a hub that moved to RAM, `cleanBefore` returns the order's time or now.
Go marks no use of a cache file younger than an hour, which is why `buildCacheMarkInterval` exists.
A run granted during the clean-up can so use a file written 20 minutes ago and lose it mid-build, which gives a false gate failure.
A hub's move to RAM opens the same window for its peer's other hubs on disk.

### [MEDIUM] The held parts of a missing dependency are never marked

**Location:** `lymnet/farmserve/language.go:325`

**Issue:** `markHeldDependenciesUsed` skips each dependency in `missing`, and `installFile` keeps an existing file with its old time.
When a cache holds only a module's `.mod` and a run now needs its zip, the zip is sent and the old `.mod` stays unmarked.
The next hourly clean-up, or a live trim, finds it older than a day and older than the oldest grant, and removes it under the run.

### [MEDIUM] A module name from a peer can panic the farm server

**Location:** `lymnet/farmserve/golang.go:94`

**Issue:** `markUsed` builds a glob from the module's name and panics on a bad pattern.
`ModuleCacheFile` and `IsModuleFile` let a `[` through, so the comment above the glob does not hold for outside data.
Once such a module is held, the next lease that names it ends the server.

### [MEDIUM] A run directory with a read-only directory stays on disk

**Location:** `lymnet/farmserve/peerroot.go:159`

**Issue:** `runDir.remove` calls `os.RemoveAll`, which fails for the farm user on a directory without write permission that holds files.
A test that fills a Go module cache in its temporary directory leaves such directories.
`endLease` then only logs that the directory is left behind, and a clean-up treats no run directory as an item.
On disk the hub's files so stay until the server's next start, against the entry's limit of one day.
The start sweep uses `removeTree`, which handles this case.

### [MEDIUM] Removing a dropped peer blocks every disk grant

**Location:** `lymnet/farmserve/rootkeeping.go:128`

**Issue:** `removePeer` holds `r.mu` through two `removeTree` calls, each of which walks the peer's directory twice.
`newRun` calls `root.peer`, which takes the same lock for each grant.
The entry says that a grant must not wait for a walk of the whole cache.

### [MEDIUM] `empty` leaves what a run used after the order

**Location:** `lymnet/farmserve/diskroot.go:328`

**Issue:** After the last run ends, the clean-up removes only what was last used before the order's own time.
Everything the run marked or wrote after the order is newer, so it stays for up to a day.
`docs/gate-farm.md` and the verb's note both say that it goes once the run has ended.

### [MEDIUM] One unreadable peer stops the trim for all

**Location:** `lymnet/farmserve/diskroot.go:128`

**Issue:** `peerItems` returns the first peer's listing error, and `trimUnused` then trims nothing and records nothing.
`clean` skips such a peer, but leaves its bytes out of what it records, so `space` reports less than the root holds.
A run can cause this with one unreadable directory in a cache it writes, and new runs are then granted past the bound.

### [MEDIUM] Nothing says that an older hub is kept in RAM

**Location:** `lymnet/farmserve/connection.go:565`

**Issue:** The entry's point 8 asks that an older farm or an older hub keeps the RAM root "and says so".
Only the older farm's case has a message, from `farmStorageNote`.
`queueLease` turns an empty storage into RAM without a word.

### [MEDIUM] The disk root outlives the farm role

**Location:** `lymnet/farmserve/rootkeeping.go:80`

**Issue:** `serverKeeper.act` stops the farm server once the record runs tier runs for no sender.
All clean-up, and the `empty` order, runs only in that server.
After `lym peer leave` the files of every hub so stay on disk, and nothing removes them later.

### [LOW] A shared wheel can go while a marker still lists it

**Location:** `lymnet/farmserve/trim.go:424`

**Issue:** `ownSharedParts` gives a shared wheel to one marker when the items are listed.
A grant may mark another marker that lists the wheel before the removal, which re-checks only the chosen marker.
The kept marker then reports the package held, so the wheel is not sent again.
Before this change such an item went only while no run held slots.

### [LOW] A queued request keeps disk after `off`

**Location:** `lymnet/farmserve/connection.go:589`

**Issue:** `storageFor` is asked when the request is queued, and `answerLease` does not ask again.
A request that waited while the operator turned disk off then writes to a disk the machine no longer allows.

### [LOW] An identity can go before its peer's files

**Location:** `lymnet/farmserve/prune.go:63`

**Issue:** `pruneRevokedPeers` only warns when a removal fails, and it does not reach a disk root that did not open.
`pruneIdentities` then drops the identity regardless.
`peers` gives the leftover directory another free identity, which cannot read it, and that listing failure is the one F7 describes.

### [LOW] A failed emptying of the RAM root counts as done

**Location:** `lymnet/farmserve/rootkeeping.go:101`

**Issue:** `giveBack` logs a listing error and returns, and `keepRoots` still records that the root was emptied.

### [LOW] Equal orders may compare as different

**Location:** `lymnet/farmserve/diskroot.go:259`

**Issue:** `emptyBefore` is decoded anew at each policy read, and an offset other than the server's own gives a new location each time.
The comparison with `!=` then never finds two orders equal, so an order open beside a run has the root walked each minute.

### [LOW] The setup scripts are unchanged

**Location:** `lymnet/peerengine/windowssetup.go:118`

**Issue:** The entry says to update `docs/gate-farm.md` "and the setup scripts with it".
The change description argues that no change is needed, which the code supports for memory at run time, but no ruling accepts it.

### [LOW] Comments and a help text still name the RAM root alone

**Location:** `lymnet/netdirs/farmnames.go:100`

**Issue:** With the default storage, run directories, tree stores and kept builds lie in the disk root.
The constants' docs, some docs in `lymnet/farmserve`, and the `ram-root` help say otherwise.
The docs of `Leave` and of two `markUsed` methods are stale for the same change.

### [LOW] `identityOfPeer` describes the old directory

**Location:** `lymnet/farmserve/identity.go:115`

**Issue:** Both callers now pass the empty directory that records a peer's id, while the caches lie in each root.
The refusal tells the operator that the directory holds caches.

### [NIT] The note can name the wrong cause

**Location:** `internal/gatecli/farmattempt.go:83`

**Issue:** A farm whose disk root failed to open answers `ram` just as one whose machine allows no disk does.
The note names only the second cause.

### [NIT] An unasked rename in a test

**Location:** `lymnet/farmserve/runner_integration_linux_test.go:178`

**Issue:** The two locals did not use the renamed type, so nothing forced the rename.

## Answers to the focus questions

- **Separation of the roots:** no path of a run on `ram` reaches the disk root.
  Its run directory, temporary files, caches, prebuilt binaries, tree store and kept builds all come from the `hubStores` of its grant.
  `TestAHubsFilesLieInTheRootOfItsStorageAlone` looks for any regular file under the disk root's peers during and after such a run, so it fails if one is written there.
  An own-user server's log stays in the install directory, as before, and holds no command output.
- **Removal against live runs:** F1, F2 and F10.
  A kept build, a held prebuilt binary and a marked tree store are safe.
- **Orders and timing:** F4, F6, F9, F11 and F14.
  The hourly clean-up with its margin holds the 24-hour rule for every item it lists.
  A hub's move to RAM survives a restart, since its mark on disk makes the next RAM grant note it again.
- **Last use:** for every kind of item, the path a grant marks is the one the clean-up reads, apart from F2.
- **Grant cost and accounting:** F5 and F7.
  `pressure` itself reads only the disk's free space and the policy.
- **Sizing and fallback:** the default bound, `off` and the emptying of the RAM root behave as asked, apart from F11 and F13.
- **Mixed versions and reporting:** F8 and F18.
  `lym gate status` shows size, free space and bound of both roots.
- **Docs and pattern:** F15, F16 and F17.
  `PATTERN-gate-farm` agrees with the code.

## Rejected

- `code-correctness` F9, a disk bound so large that the trim's arithmetic overflows: it takes an operator to type a bound of some three million terabytes on their own machine.
- `code-scope` F2 at MEDIUM, class scope: kept as F15 at LOW, class decision, since the run-time half of the point is built and a script change forces every farm machine to run it again.
