---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    location: internal/lymrelease/holds.go:62
    summary: "The plugin tree hash counts Claude Code's `.in_use/<pid>` session markers in the cache version directory, so a machine with a session holding the plugin never holds a verified release and every offer re-mirrors it"
    fix: "In `treeHashesTo` (internal/lymrelease/holds.go), drop from the `DiskTree` result the files Claude Code itself writes into a cache version directory before calling `TreeHash`: every path under the top-level `.in_use/` directory, and the top-level file `.orphaned_at` (that second name is unverified, no instance was found to read). Declare both names as constants beside `InstalledPluginsPath`. Leave `DiskTree` over the extracted tar in `extractCheckedPlugin` as it is. Add a row to `TestHolds` (internal/lymrelease/holds_test.go) that writes `.in_use/1234` into the cache directory and wants `Holds` true, and say in the verified-release paragraph of internal/lymrelease/doc.go that Claude Code's own markers do not count."
    origin: lens:code-correctness
  - id: F2
    severity: MEDIUM
    class: design
    location: tools/deploy/release.go:151
    summary: "The manifest names `git rev-parse HEAD`, but nothing checks that the built lym carries that stamp, so a deploy from a linked worktree or with -buildvcs=false signs a release every receiver refuses"
    fix: "In `writeRelease` (tools/deploy/release.go) read the installed lym's stamp with `buildvcs.OfFile(filepath.Join(destDir, binaryName()))`, carry its `Revision` in a new `releaseInput` field, and have `signRelease` refuse when it differs from `commit`. The refusal names the way forward: deploy from a checkout whose `.git` is a directory, without `-buildvcs=false` in `GOFLAGS`. Add a refusal row to `TestSignRelease` for a revision that differs, including an empty one."
    origin: lens:code-correctness
  - id: F3
    severity: LOW
    class: design
    location: internal/lymrelease/runprobe.go:39
    summary: "A probe that never started for a machine reason, such as fork EAGAIN or ENOMEM or an open-file limit, records the release as refused, which keeps the farm down until a newer signed deploy"
    fix: "In `RunProbe` (internal/lymrelease/runprobe.go) also return `ErrProbeInterrupted` when `errors.Is(err, ...)` matches `syscall.EAGAIN`, `syscall.ENOMEM`, `syscall.EMFILE` or `syscall.ENFILE`, and name a machine that could not start the process among the interrupted cases in the function's doc comment. Keep other start failures, such as an exec format error, as refusals, which `TestAProbedReleaseIsInstalled` relies on. That `syscall.ENFILE` and its siblings compile for Windows was not checked."
    origin: lens:code-correctness
  - id: F4
    severity: LOW
    class: design
    location: internal/lymrelease/plugintar.go:128
    summary: "Extraction takes permission bits verbatim from the unchecked tar header, so a carrier can make files of a validly signed release group- or world-writable"
    fix: "In `extractTarEntry` (internal/lymrelease/plugintar.go) derive the mode from the header's owner execute bit alone: 0o755 when `header.Mode&0o100 != 0`, else 0o644. These are the two modes `writeTarEntry` writes and the only distinction the tree hash checks."
    origin: lens:code-correctness
  - id: F5
    severity: LOW
    class: design
    location: internal/farmlisten/release.go:302
    summary: "Release chunks are spooled with no size limit, so the farm, which the design does not trust, can fill the temp filesystem within the ten-minute fetch bound"
    fix: "Declare a per-part byte cap as a constant in internal/farmwire beside `MaxChunkBytes` (512 MiB, the bound `farmserve` puts on an update's binary), state it in the Release section of internal/farmwire/doc.go, and have `releaseFetch.add` (internal/farmlisten/release.go) end the fetch with an error when `spool.length + len(chunk.Data)` would pass it."
    origin: lens:code-correctness
  - id: F6
    severity: LOW
    class: design
    location: internal/gatecli/farm.go:367
    summary: "The listener hashes the lym at its path only after the toolchain probes, so a deploy renaming lym meanwhile makes an old listener record the new digest and escape the replacing start"
    fix: "In `runFarmListen` (internal/gatecli/farm.go) move the `runningBinaryDigest()` call and its warning up to sit directly beside `binary := selfexec.New()`, ahead of `farmlisten.CallerToolchain`, so the digest and the binary watch read the same file."
    origin: lens:code-correctness
  - id: F7
    severity: LOW
    class: design
    location: internal/gatecli/farm.go:116
    summary: "`replaceFarmListener` reads the listener's record and ends it outside the listener's start lock, hashing the whole lym in between, so it can end a listener that has since taken a run or been newly started"
    fix: "Split `startFarmListener` (internal/gatecli/pair.go) into the locking wrapper and a body that assumes `lymdirs.FarmListenerStartLockName` is held, and have `replaceFarmListener` take that lock once around reading the facts, `runproc.EndRole` and the start, calling the body. In `replaceFarmListener` also hash the installed lym before `readListener`, so the record is read right before it is acted on. The lock is not re-entrant, so `replaceFarmListener` must not call the wrapper while holding it."
    origin: lens:code-correctness
  - id: F8
    severity: LOW
    class: consistency
    location: internal/gatecli/farm.go:207
    summary: "`Machine.ProbeBound` is set and documented as bounding a probe, but nothing reads it; the probe closure passes the constant directly"
    fix: "In `farmReleaseMachine` (internal/gatecli/farm.go) build the `lymrelease.Machine` into a variable, then set its `Probe` to a closure that calls `lymrelease.RunProbe(ctx, binary, machine.ProbeBound)`, so the field is what bounds the probe."
    origin: handler
  - id: F9
    severity: LOW
    class: consistency
    location: internal/farmlisten/release.go:26
    summary: "The dev-build cause is written out twice, in `devReleaseCause` and in `Decide`, so the Hello-time cause and the offer's verdict can drift apart"
    fix: "Export the text as a constant from internal/lymrelease (beside `Decision` in decide.go), use it in `Decide`'s dev verdict, and replace `devReleaseCause` in internal/farmlisten/release.go with it."
    origin: lens:code-affected-set
  - id: F10
    severity: LOW
    class: design
    location: tools/deploy/main.go:157
    summary: "The static link flags apply on every OS, and Apple's linker does not link static executables, so a production deploy on macOS would fail where it built before"
    fix: "In `programs` (tools/deploy/main.go) set `lym.buildTags` and `lym.linkFlags` only when `runtime.GOOS != \"darwin\"`, and say in the comment why. `TestBuildCommand_ProductionLymLinksStatically` runs `programs` on the host's OS, so its production row needs the same condition. The macOS link failure was not reproduced, and whether macOS is a deploy host is unverified (the tree carries darwin branches)."
    origin: lens:code-affected-set
  - id: F11
    severity: LOW
    class: consistency
    location: internal/farmlisten/release_test.go:242
    summary: "The stalled-fetch row waits for every `lym-release-fetch-*` spool in the shared run directory to vanish, so it depends on its parallel siblings' fetches and listeners ending"
    fix: "In the `AStalledFetchIsAbandonedAndTheNextConnectionsOfferFetchesAgain` row of internal/farmlisten/release_test.go, drop the `filepath.Glob` loop and the `runDir` lookup. Instead re-send the offer on the same connection every few milliseconds, under the same one-minute deadline, until `fetches` receives (as the other-key row does), which happens only once the stalled fetch is abandoned; then keep the disconnect, reconnect and second-fetch assertions. That the changed row still fails with the fetch bound broken is unverified; the default bound of ten minutes exceeds the deadline."
    origin: handler
  - id: F12
    severity: NIT
    class: consistency
    location: docs/overview.md:327
    summary: "The package tree line for internal/lymrelease names only the manifest, hash, serial and release directory, not the keys, pin, plugin mirror, verified-release check and install the package also holds"
    fix: "Extend the `internal/lymrelease/` line in docs/overview.md to name the release key and pin, the plugin tar and mirror, the verified-release check and the install."
    origin: lens:code-affected-set
  - id: F13
    severity: NIT
    class: consistency
    location: internal/githubclient/credentialdir.go:38
    summary: "`CredentialDir`'s comment still says only the GitHub token cache and the Slack token file live in the directory"
    fix: "In the doc comment at internal/githubclient/credentialdir.go:38 name the release private key beside the two token files. The later mention at line 137 is about token files at the old place and stays."
    origin: lens:code-affected-set
---

### [BLOCKING] Claude Code's session markers break the verified-release check

**Location:** `internal/lymrelease/holds.go:62`, `internal/lymrelease/tree.go` (`DiskTree`), `internal/lymrelease/install.go` (`mirrorPlugin`)

**Issue:** `DiskTree` lists every non-directory entry under the plugin's cache version directory.
Claude Code writes `.in_use/<pid>` files into that directory while a session has the plugin loaded;
the cache directories of other plugins on this machine hold them now.
The `ly` directory held none when listed, so that it gets them too is inferred from those.
While a marker exists, `Holds` is false for a correctly installed release: each offer decides install, fetches every part again, and `MirrorFiles` removes the directory under the running sessions.
D1 defines the hash over the plugin's tracked files, and these markers are not among them.
A receiving machine runs agents, so this is its normal state.

### [MEDIUM] A release can be signed for a lym that cannot pass its own probe

**Location:** `tools/deploy/release.go:151`, `internal/lymrelease/install.go` (`probeStagedLym`)

**Issue:** The probe answers with `buildvcs.Running().Revision`, the toolchain's VCS stamp.
The toolchain stamps only when `.git` is a directory, so a build from a linked worktree, or with `-buildvcs=false`, carries no revision.
The deploy still signs `HEAD` as the commit, each receiver records the serial refused, and its farm takes no run until a newer signed deploy.

### [LOW] A machine fault at probe start is recorded as a refusal

**Location:** `internal/lymrelease/runprobe.go:39`

**Issue:** Only a cancelled context, `ETXTBSY` and a termination signal count as interrupted.
A fork or descriptor failure says nothing about the new `lym`, yet `probeStagedLym` records the serial refused.

### [LOW] Tar header permissions reach the installed plugin

**Location:** `internal/lymrelease/plugintar.go:128`

**Issue:** The signature covers only the git mode, and the header's other permission bits are applied as sent.
`MirrorFiles` passes them on, trimmed only by the umask.
The raw tar stored in the release directory carries the same unchecked header fields; a receiver that normalizes at extraction is not affected by them.

### [LOW] The release spool has no size limit

**Location:** `internal/farmlisten/release.go:302`

**Issue:** `releaseFetch.add` appends every fitting chunk.
A farm can offer any validly signed release and then stream without end until the fetch bound.

### [LOW] The recorded binary digest can name a binary the listener does not run

**Location:** `internal/gatecli/farm.go:367`

**Issue:** `CallerToolchain` starts programs between `selfexec.New()` and the hash.
A rename of `lym` in that time records the new digest for the old code, so the replacing start takes the listener as current.

### [LOW] The replacing start decides and ends without the start lock

**Location:** `internal/gatecli/farm.go:116`

**Issue:** `startFarmListener` reads the record and ends a listener under the start lock; `replaceFarmListener` does both outside it, with a hash of the static binary between the read and the `EndRole`.
D7 ends a listener only when it records no active run.

### [LOW] `Machine.ProbeBound` bounds nothing

**Location:** `internal/gatecli/farm.go:207`

**Issue:** The field's doc says it bounds one probe, and card 8 has `RunProbe` take it in production.
No code reads it.

### [LOW] The dev-build cause is duplicated

**Location:** `internal/farmlisten/release.go:26`, `internal/lymrelease/decide.go:62`

**Issue:** Two literals state one cause for one machine state.

### [LOW] The static link is applied on macOS too

**Location:** `tools/deploy/main.go:157`

**Issue:** `-linkmode external -extldflags -static` is added to every production `lym` build.
macOS has no static C runtime, so that link is expected to fail there; this was not run.
D2's ground is the C library of a Linux receiver.

### [LOW] The stalled-fetch row reads other tests' spools

**Location:** `internal/farmlisten/release_test.go:242`

**Issue:** The other-key row in the same test draws a fetch whose spool lives in the same process run directory until its listener stops.
The stalled-fetch row passes only once that sibling has ended.

### [NIT] The package tree line is out of date

**Location:** `docs/overview.md:327`

**Issue:** The line describes what the package held before the later cards.

### [NIT] A credential directory comment is out of date

**Location:** `internal/githubclient/credentialdir.go:38`

**Issue:** The diff updated the same list in `githubclient/doc.go` and `lymdirs`, not here.

## Rejected

- Claude Code's plugin paths in `internal/lymrelease` as a `PATTERN-shuttle-provider-seam` violation (raised by `code-affected-set` as a point to check): the entry governs touching a provider or a shuttle run, the deploy already wrote the same cache path outside the engine directory, `.claude` paths stand in other packages outside it, and D1 has `lymrelease` name the record's path.
- The second half of `code-correctness`'s F7, that the verb can wait on an active run through the start lock: a call holds that lock across `awaitListenerDrain` only while the record holds an active run, and `ReplaceListener` then decides to leave before touching the lock.
- The `libc.a` build prerequisite on some Linux distributions (second half of `code-affected-set`'s F4): D2 decides the static link, which needs it.
