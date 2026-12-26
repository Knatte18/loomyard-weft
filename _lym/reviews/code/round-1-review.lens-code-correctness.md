```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness review of the lines this diff changes, each function run on concrete cases, read-only.

## Functions and branches run

**diskroot.go**
- `openDiskRoot`, missing or existing dir, mkdir failure: correct.
- `space`:
  - unmeasured root gives held 0, and the bound is taken from free space: correct.
  - a statfs failure is returned: correct.
  - free space that grew clamps held to 0: correct.
- `pressure`, under the floor, over the bound, past 80 %: correct, and it walks nothing.
- `trimUnused`:
  - zero and set `keepSince`, held under target (negative shortfall), list error: correct.
  - precedence of `free+held>>20`: correct.
  - a very large set bound: wrong, F9.
- `runBytes` and `bytesBelow`, no peers, unreadable directory: correct (undercounts, as documented).
- `holdHub`, existing mark, write failure: correct.
- `leaveHub`, no mark, mark present, server restart in between: correct.
- `cleanDue`:
  - first call, an hour later, `off` then `on`, a run ending: correct.
  - a new order beside a run: wrong when the stored time zone differs from the server's, F8.
- `clean`:
  - no run, an old run, a failed peer listing: correct for `off` and `empty`, which each hourly clean-up repeats.
  - a run granted while it works: wrong, F1.
  - an item the cache holds only in part: wrong, F2.
- `cleanBefore`, zero `oldest`, `oldest` older than a day, `emptyBefore` older than a day: correct.
- `leftBehind`, own store, other hub's store, shared cache, another peer: correct.

**golang.go, language.go, dotnet.go, rust.go**
- Go `markUsed`, normal module, upper-case (`!`) path, `.mod` alone: correct. A name holding `[`: wrong, F3.
- `markPathsUsed`, `markDependencyDirsUsed`, empty list, missing path: correct.
- `useDependencies`, `act` failure, nothing wanted: correct, and there is no lock-order deadlock with `removeItems`. A partly held dependency: wrong, F2.

**trim.go, buildstore.go, treestore.go**
- `removeItems`, `removeUnused`, `markPath`, gone file, store with no list, held prebuilt binary: correct. A wheel two markers share: wrong, F4.
- `layOut`, missing key, build removed mid-copy, copy failure: correct.
- `removeKeptBuild`, leftover `.gone-` directory: correct, since the leftover is listed as an item itself.
- `joinLease`, no list, broken store: correct.

**scheduler.go, rootrules.go**
- `measure`, `grantHeads`, `grant`: correct for an empty queue, a head on the other root, a head whose root is trimming, a changed `active` count, a trim beside a run on the other root, and a refusal after a trim.
- `use`, `release`, `forgetTrimsLocked`, no holder: correct.
- `weighRoot`, `noRootRefusal`, `busyAfterTrim` for disk: correct.

**storageroot.go, rootkeeping.go, prune.go, serve.go**
- `identity`, `makeOwnedStores`, `removeEarlierCaches`, new peer, caches of another id, chown failure: correct.
- `peer`, `peers`, `sweep`, missing `peers` directory: correct.
- `prepareRoots`, `prepareDiskRoot`, no RAM root, no disk root: correct.
- `giveBack`, never-used root, running run: correct. A failed listing: wrong, F7.
- `pruneRevokedPeers`, unreadable policy, covered peer: correct. `pruneIdentities` after a failed peer removal: wrong, F6.

**connection.go, servedhub.go, peers.go**
- `storageFor`, `storesIn`, no disk root, empty storage: correct.
- `queueLease` to `answerLease`, cancelled lease, refused lease, `act` failure: correct. `off` set while the request waits: wrong, F5.
- `queueReport`, no roots, statfs failure: correct.

**peerengine, peercli, gatecli, gateslot**
- `BoundMB`, set bound, small disk, 0 available: correct.
- `SetDiskRoot`, policy write failure: correct.
- `changedDiskRoot`, 0, negative, a word: correct. A huge number: F9.
- `farmStatusOf`, nil disk root: correct.
- `decodeConfig`, unknown storage: correct.
- `farmStorageNote`, an older farm, `off`: correct. A farm whose disk root failed to open: wrong, F10.

## Findings

**F1. MEDIUM, design. `lymnet/farmserve/rootkeeping.go:91` (`keepRoots`), with `diskroot.go:267`**
- Summary: an ordered clean-up that starts with no run on disk can remove Go build cache files from under a run granted while it works.
- `oldest` is read once, then `clean(oldest)` runs without holding disk grants. A full trim does hold them, through `trimming`.
- With an `empty` order, `off` or a moved hub, `cleanBefore` returns `emptyBefore` or `now` (`diskroot.go:328-333`).
- Go marks a cache file only when its time is an hour old or more (`mtimeInterval` in Go's `cache.go:348-370`). The constant `buildCacheMarkInterval` in `trim.go:31` exists for the same reason.
- Case: the operator runs `empty`, and a run is granted during the removal. It uses an object written 20 minutes ago, Go sets no new time, `usedSince` is false, and the file goes mid-build.
- Emptying a large root takes long, so the window is not small. A moved hub opens it for the peer's other disk hubs too.
- Fix direction: hold disk grants during a clean-up that carries an order, or re-read the oldest grant before each removal.

**F2. MEDIUM, design. `lymnet/farmserve/language.go:325` (`markHeldDependenciesUsed`), with `dependencies.go:131`**
- Summary: the parts a cache already holds of a dependency reported missing are never marked, so a clean-up or live trim can remove them while the run uses them.
- The marking skips every dependency in `missing` (`language.go:327`), and `installFile` keeps an existing file with its old time (`dependencies.go:133`).
- Case 1: a module's zip and `.mod` expire in one clean-up, while its extracted directory, made minutes later, stays. The next grant reports the module missing and the zip is sent again. The extracted directory keeps its day-old time, and Go uses it.
- Case 2: only the `.mod` was held (`MetadataOnly`), and a run now needs the zip too. The old `.mod` stays unmarked.
- The next hourly clean-up (`diskroot.go:299`) removes the item because it is older than both 23 hours and an hour before the oldest grant. So does `trimLive`, which on disk takes any item and starts with the oldest.
- The doc's claim that a live trim keeps what a run may use (`diskroot.go:116-118`) does not hold here.
- Fix direction: mark what the cache holds of every wanted dependency, missing ones included, and set the time of a file `installFile` keeps.

**F3. MEDIUM, design. `lymnet/farmserve/golang.go:94` (`goSumDependencies.markUsed`)**
- Summary: a Go dependency whose name holds an unclosed `[` panics the farm server, which ends every peer's runs.
- The comment says a module path holds no pattern character, but nothing on the farm checks that. `ModuleCacheFile` bars only `!`, `\` and invalid paths (`farmlang/layout.go:139-150`), and `IsModuleFile` checks only the path form and suffix (`layout.go:154-166`).
- Case: a caller names `a[b` and sends its files, which install. The next lease finds it held, `filepath.Glob` returns `ErrBadPattern`, and `panic(err)` runs in a goroutine with no recover.
- The name comes from another machine, so this is outside data. A `*` in a name marks other modules of the same peer.
- Fix direction: build the paths from `ModuleFileSuffixes()` instead of a glob, or log the error and return.

**F4. LOW, design. `lymnet/farmserve/trim.go:208` (`removeUnused`)**
- Summary: a clean-up or live trim beside a run can remove a wheel that another, just marked Python marker lists, and that marker then reports the package held for good.
- `ownSharedParts` gives a shared wheel to one marker when the items are listed (`trim.go:379-401`). `removeUnused` re-checks only the chosen item's own marker.
- Case: the cp312 marker (25 h old) owns the wheel and the cp313 marker is 26 h old, so both are chosen. A grant marks cp313 meanwhile. The clean-up keeps cp313 and removes cp312 with the shared wheel.
- `missingDependencies` checks the marker alone, so the wheel is never sent again while cp313 stays in daily use.
- Before this diff only a trim with no run beside it removed such items (`liveTrimmable`).

**F5. LOW, design. `lymnet/farmserve/connection.go:565` (`queueLease`)**
- Summary: a request that waits in the queue still gets disk after the operator turned disk off.
- `storageFor` is asked once, when the request is queued. `answerLease` re-reads the policy through `admit` but not the storage.
- The verb's help says a running server takes each change at its next lease (`peercli/cli.go:321`).

**F6. LOW, design. `lymnet/farmserve/serve.go:271` (`pruneIdentities`)**
- Summary: a dropped peer's identity is removed even when its files could not be, or when the disk root did not open.
- `pruneRevokedPeers` only warns on a failed removal (`prune.go`), and `pruneIdentities` then runs regardless of its own condition, "Call it once no root holds a file of such a peer".
- `peers()` then gives the leftover directory the first free identity (`identity.go:115-137`). Listing it as that user fails, and `peerItems` returns the error for the whole root (`trim.go:266`).
- From then on every trim of that root logs "nothing is trimmed".

**F7. LOW, design. `lymnet/farmserve/rootkeeping.go:101`**
- Summary: a failed emptying of the RAM root counts as done.
- `giveBack` only logs a listing error, and `keepRoots` sets `ramEmptied = ended` anyway. The memory is not given back until another RAM run has ended.

**F8. LOW, design. `lymnet/farmserve/diskroot.go:259` (`cleanDue`)**
- Summary: `orders != r.tried` compares a `time.Time` with `!=`, which also compares its location pointer.
- `emptyBefore` is decoded from JSON at each policy read. When its offset is not the server's local one, each decode makes a new `*Location`, so equal orders never compare equal.
- The server then walks the whole disk root every minute while a run is on disk. It needs a server whose `TZ` differs from that of the shell that ran `empty`.

**F9. NIT, design. `internal/peercli/diskroot.go:86` (`changedDiskRoot`)**
- Summary: a bound has no upper limit, and `trimUnused` overflows on a huge one.
- `BoundMB(...) << 20` and `bound*trimTargetQuarters` (`diskroot.go:142-143`) wrap for a bound of some 3e12 MB or more. A trim that runs then has a wrong target and may remove far too much.

**F10. NIT, design. `internal/gatecli/farmattempt.go:83` (`farmStorageNote`)**
- Summary: the note says the machine "allows its farm no disk" also when the farm's disk root failed to open.
- `prepareDiskRoot` returns nil on that failure (`rootkeeping.go:68-71`), and the grant then names `ram` just as it does under `off`. The operator is sent to the wrong cause.

## Tool calls

1. One Bash call that read:
   - `farmlang/layout.go:136-278`, because my context cut off before `ModuleCacheFile`'s and `IsModuleFile`'s full checks, which F3 needs;
   - `ramroot_linux.go:54-100` and the end of `freespace.go`, because only their changed lines were shown;
   - Go's own `cache.go`, for the marking interval F1 rests on.

I made no throwaway repository and changed nothing.
