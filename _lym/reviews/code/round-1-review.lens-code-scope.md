```yaml
lens: code-scope
outcome: reported
```

Task: the `code-scope` lens, tracing the diff's changes to the goal points of the board entry. The record holds no `Added after Discussion` entry and no commit carries a `Pattern-Departure:` trailer.

**Per change**

| # | Change | Traces to |
|---|---|---|
| C1 | `gate.farm.storage` key, template, validation, docs (`internal/gateslot`) | Work 1, "Per hub" |
| C2 | `Storage` in lease request and answer; `farmStorageNote` and its print; `storageFor` | Work 1, 3, 8 |
| C3 | `storageroot.go`, `farmRoots`, `hubStores`; second root, view kept at the RAM root's path | Work 2 |
| C4 | Own-user caches moved into each root, `ownStores.identity`, `removeEarlierCaches`, `pruneIdentities`, `shortMB` zeroing dropped | forced by C3 |
| C5 | Per-root scheduler state, `useDisk`, `measure` and `weigh` per root, `rootName` in refusals | Work 2 and 4 |
| C6 | `lym peer disk-root`, `DiskRootSettings`, `SetDiskRoot`, policy and record fields | Work 3, 4 (empty verb) |
| C7 | `diskroot.go`, `rootkeeping.go`: day-old clean-up, orders, hub marks, prune while serving, start sweep | Work 4 |
| C8 | Free-space accounting between measurements; run files counted in the bound | "Watch out for" 1 and 2 |
| C9 | `markUsed` for Go and NuGet, shared marking helpers (Rust refactored onto them), tree store marked by each grant | Work 5; the tree store and Rust parts are forced by it and Work 4 |
| C10 | `uses` lock, `keepSince`, kept build marked before its copy and renamed before removal | Work 4 "never one a run holds"; "Watch out for" 3 |
| C11 | `giveBack` of the RAM root's caches after an hour | Work 6 |
| C12 | `ram_root.bound_mb`, `disk_root` in the queue report and `gate status` | Work 7 |
| C13 | `docs/gate-farm.md`, `overview.md`, `languages.md`, `python-hub.md`, package docs, `PATTERN.md`, `pattern/PATTERN-gate-farm.md`; comments in `langtable`, `farmlang`, `lymdirs`, `netdirs` | "Update docs", or forced |
| C14 | New and changed tests | Work 2 ("a test holds that"), or forced |
| C15 | Local variable `ramRoot` renamed `storageRoot` in `runner_integration_linux_test.go` | none (F3) |

**Per decision**

| Decision | Built by |
|---|---|
| Per hub, `disk` default | C1, C2 |
| Nothing on disk past a day | C7, C9 |
| The distribution's own disk, no virtual disk | C3 |
| Work 1 | C1, C2, C3 |
| Work 2 | C3, C4, C5, C14 |
| Work 3 | C6, C2 |
| Work 4 | C7, C10, C6, C5 |
| Work 5 | C9 |
| Work 6 | C11; the machine's memory sizing is untouched (F2) |
| Work 7 | C12 |
| Work 8 | C2, for an older farm; the "says so" for an older hub is built by none (F1) |
| Watch out: bound covers run files | C8 |
| Watch out: no walk before a grant | C8 |
| Watch out: open files, links, one file system | C10, C3 |
| Update `docs/gate-farm.md` | C13 |
| Update the setup scripts | none (F2) |

**Findings**

**F1. MEDIUM, scope, `lymnet/farmserve/connection.go:565`**
- Summary: an older hub on a newer farm keeps the RAM root, but nothing says so.
- Work 8 reads "An older farm or an older hub on the other side keeps today's RAM root, and says so."
- Evidence: `queueLease` overwrites `request.Storage` with `storageFor(...)`, which returns RAM for an empty storage (`servedhub.go:83-88`). It logs nothing and does not tell an older hub from one that asked for `ram`.
- The only message is `farmStorageNote` (`internal/gatecli/farmattempt.go:404-411`), which a new caller prints about an older farm.
- `_lym/landing/summary.md` confirms it: "an older hub names no storage and prints nothing new".
- Fix: in `queueLease`, before the overwrite, log a line when `request.Storage` is empty. It names the peer and hub and says the caller's build names no storage, so its files lie in RAM. The caller is old and cannot be made to print it, so the farm's log is the place.

**F2. MEDIUM, scope, `lymnet/peerengine/windowssetup.go:107`**
- Summary: the entry asks to update the setup scripts, and the diff changes none of them.
- The entry says "Update `docs/gate-farm.md` and the setup scripts with it", and Work 6 says that where disk is allowed the root "no longer needs 16 GB of the machine's memory at all times".
- Evidence: the script still has WSL's memory fit "a RAM root of {rootmb} MB or more beside the test processes of {slots} run slots" (`windowssetup.go:107`), with `rootMB` from `RAMRootMB` (`:225`). That never goes below `FarmRAMRootLeastMB`, 16 GB (`ramroot.go:16`, `:50-56`).
- So a machine that serves only `disk` hubs is still set up for 16 GB of RAM root. The step's comment (`:118`) also names the install directory without the disk root it now holds.
- The summary argues that no change is needed because a tmpfs takes memory only for its files. That supports the runtime half of Work 6, but it is the writer's own claim and no ruling accepts it.
- Fix: at least name the disk root in the comment at `:118`. Whether the 16 GB floor should drop where disk is allowed is open, since a `ram` hub may still come, so the handler may prefer class `decision` for that part.

**F3. NIT, scope, `lymnet/farmserve/runner_integration_linux_test.go:178`**
- Summary: a rename of local variables that no change forces.
- Evidence: `ramRoot := t.TempDir()` became `storageRoot := t.TempDir()` in two subtests (diff part 4, hunks at 175, 211, 222 and 300). The renamed type `ramRoot` is not used there, so the locals still compiled. One subtest is still named `TwoRunsUnderOneRAMRootShareTheBuildCache`, and the new local now shadows the type `storageRoot`.
- Fix: restore `ramRoot` in both subtests.

**Tool calls**
1. Grep of `setup.go`, `windowssetup.go` and `start.go` for the RAM root, with `ramroot.go` lines 10-112. My context held only file names and single comment lines, and F2 needed the script's sizing.
2. Grep for `Storage` in `farmlisten`, `farmcaller`, `farmserve` and `gatecli`. I needed to confirm that no other site reports an older hub, for F1.

I created no throwaway repository.
