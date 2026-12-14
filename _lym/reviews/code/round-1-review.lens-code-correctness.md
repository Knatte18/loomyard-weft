```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the functions, branches and failure paths the diff adds or changes.

**Checked (function or branch: case run → verdict)**
- `NextSerial`, `Sign`, `Verify`: clock behind floor, changed bytes, other key or platform → correct.
- `ReadRelease`, `ReleaseSerial`, `WriteRelease`: empty dir, tar read failure part way → correct.
- `EnsureKey`, `PrivateKey`, `ParseKey`, `ReadPin`, `WritePin`, `ClearPin`, `Trusted`: none, short key, own key pinned → correct.
- `TreeHash`, `DiskTree`, `Holds`: skipped plugin and missing dir correct; dir with a Claude Code marker **wrong (F1)**.
- `WritePluginTar`: `./plugins/ly` source, symlink, gitlink mode → correct. `ExtractPluginTar`: escaping names and symlinks correct; hostile header modes **wrong (F4)**.
- `Decide`: each branch → matches card 8.
- `Install`, `installParts`, `stageBinary`, `replaceLymfarm`, `storeRelease`: part mismatch, death after each step, second waiter → correct apart from F1.
- `probeStagedLym`: unstamped build **wrong (F2)**. `RunProbe`: fork failure **wrong (F3)**; signal, ctx and timeout cases correct.
- `greet`, `standingReleaseCause`, `setReleaseDown`, `offer`, `install`, `awaitInstall`, `drainWhen`: decision branches, drain during fetch, ctx end → correct.
- `releaseFetch`: bad offset, empty part, discard then late chunk correct; unbounded size **(F5)**.
- `runningBinaryDigest`: lym renamed during startup **wrong (F6)**.
- `replaceFarmListener`: concurrent start **(F7)**.
- `runReleaseKey`, `runReleaseTrust`, probe verb and pre-run skip, `signRelease`, `writeRelease`, `startListeners`, `readHubFarm`, `buildCommand`: correct for the cases run (no key, no hub connected, failed start, broken pin).

**Findings**

**F1. BLOCKING, design.** `internal/lymrelease/holds.go` (`Holds`/`treeHashesTo`), `tree.go` (`DiskTree`), `install.go` (`mirrorPlugin`).
Claude Code's `.in_use/<pid>` markers in the plugin cache version directory are hashed as plugin files, so `Holds` is false while any session has `ly` loaded.
- Each later offer then decides install, fetches every part again and runs `RemoveAll` on the cache directory under the running sessions, markers included.
- The verified-release check of D1 fails on a machine that does hold the release.
- Evidence: `~/.claude/plugins/cache/scribe/scribe/1.1.0/.in_use/3711698` holds `{"pid":3711698,"procStart":"34432326"}`; `DiskTree` walks every non-directory entry.
- The `ly` 1.0.0 cache here had no marker when listed. That `ly` gets one while loaded is inferred from the other plugins' directories.

**F2. MEDIUM, design.** `tools/deploy/release.go` (`writeRelease`) with `internal/lymrelease/install.go` (`probeStagedLym`).
The manifest's commit is `git rev-parse HEAD`, while the probe prints the toolchain's VCS stamp, which nothing at deploy time checks against it.
- Go 1.26.8 detects Git only when `.git` is a directory (`cmd/go/internal/vcs/vcs.go:217-219`, `isDir: true`).
- A production deploy from a linked worktree, or with `-buildvcs=false` in `GOFLAGS`, therefore signs a release whose `lym` answers commit `""`.
- Every receiver refuses it (`commit != manifest.Commit`) and its farm goes down until a newer signed deploy.
- The installed `lym` here is stamped, so the last deploy came from a checkout with a `.git` directory.

**F3. LOW, design.** `internal/lymrelease/runprobe.go` (`RunProbe`).
A probe that never started for a machine reason (fork `EAGAIN` or `ENOMEM`, `EMFILE`) is not interrupted: only `ctx`, `ETXTBSY` and a signal are.
- `probeStagedLym` records the serial refused, and the farm stays down for this hub until a newer signed deploy.
- This says nothing about the new `lym`, and `ErrProbeInterrupted`'s own comment covers a probe that "never started".

**F4. LOW, design.** `internal/lymrelease/plugintar.go` (`extractTarEntry`).
The permission bits come from the tar header verbatim, and the tree hash checks only the owner execute bit.
- A carrier can set `0666` or `0777` on files of a validly signed release; `MirrorFiles` passes them on, trimmed only by the umask (group-writable under umask 002).
- Normalising to `0755` or `0644` from the owner execute bit closes this.
- Related: `storeRelease` writes the raw fetched tar into the release directory, so header fields and bytes after the end marker are stored unchecked.

**F5. LOW, design.** `internal/farmlisten/release.go` (`releaseFetch.add`).
Chunks are spooled with no size limit; only the 10-minute fetch bound stops them.
- A farm, which the design does not trust, can offer any validly signed release and then stream until the temp filesystem, often RAM-backed, is full.

**F6. LOW, design.** `internal/gatecli/farm.go` (`runFarmListen`, `runningBinaryDigest`).
The digest is read from the path after `CallerToolchain` has run subprocesses, so a deploy renaming `lym` in that time makes an old listener record the new digest.
- The replacing start then decides an ordinary start and leaves the old listener, which only starts a new one at a later gate call.
- If the rename lands before `selfexec.New()`, the binary watch never fires either, and the old code keeps running as "current".
- Hashing next to `selfexec.New()`, or hashing the running image, closes it.

**F7. LOW, design.** `internal/gatecli/farm.go` (`replaceFarmListener`).
The facts are read and `EndRole` runs outside the listener's start lock.
- A concurrent gate call can start a new listener, or the old one can take a run, between the read and the `EndRole`, which then ends it.
- `startFarmListener` also blocks on that lock while another call holds it in `awaitListenerDrain`, so the verb can wait on an active run, against D7.

Outside my lens: `Machine.ProbeBound` (`holds.go`) is set in `farm.go` and nothing reads it.

Throwaway repositories created: none.

Tool calls:
1. `internal/buildvcs/buildvcs.go`, Go's `vcs.go` and one `.in_use` file: the manifest did not hold where the probe's commit comes from or what the markers are.
2. `.git` types of the hub's checkouts, the installed `lym`'s build info and `StampFlags` callers: needed to see whether F2 is reachable.
