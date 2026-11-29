---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:56
    summary: "D2's bootstrap sends the token in clear over /dev/tcp to whichever candidate answers first and execs the returned binary as root with no integrity check, so a LAN observer learns the token and a host answering a candidate name gets root on Septim; the stated bound covers only what the listener serves."
    fix: "In D2, replace the bootstrap with one that proves the token without sending it (the snippet sends a nonce and the listener answers with the binary plus an HMAC over nonce and binary under the token, checked with `openssl dgst -sha256 -hmac` or the binary's SHA-256 carried in the pairing and checked with `sha256sum`, both base-distro tools; record which, and that the tool is in the base distro, with the command and output that shows it). Rewrite the D2 Bound to state what the snippet accepts and what an observer learns, and drop 'which holds no hub code' (for loomyard `lymfarm` is built from the hub's own tree). Add a D2 acceptance row: a bootstrap answer with a wrong digest or MAC is refused and nothing is executed."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:52
    summary: "The first server binary is never probed, a cut download stays installed for good, the snippet never fetches again once a server exists, and how `lymfarm` is linked is undecided; so a Neve build that cannot start on Septim's older glibc leaves the farm down with no cause, and D7's 'a frozen-frame change needs a new pairing' has no path."
    fix: "In D1 decide that `lymfarm` is built with `CGO_ENABLED=0` (static, no glibc dependency) and add a tier0 or tier1 criterion that pins it from the binary's build info. In D2 have the snippet write the fetched binary to a temporary name, check it (F1's digest), run it with `--probe`, and only then rename it into place; on each start, exec the installed server and fetch again when it is missing or fails `--probe`. Rewrite D7's Bound so a frozen-frame change names the path that works: the new pairing's snippet replaces an installed server whose handshake version differs."
  - id: F3
    severity: BLOCKING
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:149
    summary: "Nothing makes the farm server single-instance: a second shortcut start or a second hub's shortcut execs a second server, whose start-time sweep deletes the first server's live run directories (a false red when the runs return results), and both servers claim the slot count and the one cache bound."
    fix: "Add to D2 and D10: the server takes an exclusive lock in the install directory at start; a snippet run that finds the lock held hands its pairing to the running server over a root-only unix socket in the install directory and exits, so a further pairing joins the running server; the start-time sweep runs only after the lock is held. Add a tier1 criterion: a second start with a new pairing adds it to the running server, and a live run's directory survives that start."
  - id: F4
    severity: BLOCKING
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:238
    summary: "D17's local rerun after a farm attempt runs inside the same `runWithSlots` lease that `retryTier` shares across attempts, so it holds a farm lease and no local slot, against PATTERN-gate-slot; its stray-file baseline is either missing or taken before the farm attempt, blaming the rerun for files local work wrote meanwhile."
    fix: "In D17 state that the farm attempt's lease is released and a local lease of the tier's slot count is acquired, with its own Wait record, before the local rerun, and that the rerun takes its untracked-file listing after that local lease is held. Add to the D17 tier0 criterion that the rerun holds a local lease and is checked against a listing taken after the farm attempt."
  - id: F5
    severity: BLOCKING
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:159
    summary: "D11 has the runner set `TMPDIR` to a plain RAM-root directory, which breaks PATTERN-lym-files' Temp root rule that no code hands a child a TMPDIR that is not an `internal/lymtemp` run directory; D10's 32-character figure is sized against the bare path, not the nested one."
    fix: "In D11 state that the runner opens an `internal/lymtemp` root under the run's RAM directory and hands its commands that root's run directory as `TMPDIR`. In D10 size the tmux socket path against that full path (the RAM run directory, the `lym-<uid>` root, the run directory and tmux's own suffix). Add the check to the D11 criterion: a command's `TMPDIR` is a lymtemp run directory under the run's RAM root."
  - id: F6
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:138
    summary: "The Goal says nothing of the code leaves WSL2 and the entry says the design must ensure it, but `swap=0`, `[automount] enabled=false` and `[interop] enabled=false` rest only on the operator doc; the network namespace does not cover the WSL interop unix socket or mounted Windows drives, and no probe refuses a Septim set up wrongly."
    fix: "Extend D9's start probes: the server refuses to start, naming the cause, when `/proc/swaps` lists any swap, when `/proc/sys/fs/binfmt_misc/WSLInterop` exists, when `/proc/mounts` holds a `drvfs` or `9p` mount of a Windows drive, or when a `WSL_INTEROP` socket is reachable. Add a tier1 criterion over injected probe paths. State in D11's Bound which channels the code closes and which remain on the operator (Windows paging and hibernation)."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:159
    summary: "D11's redirects meet the shared attempt code, which appends the tier env and rewrites GOFLAGS after the env it is handed, so a tier `HOME` or `GOCACHE` undoes them and D13's `-mod=readonly` is lost; the sent `LYM_GATE_TEST_PID` run marker and `LYM_GATE_SLOT` are caller-local and pass unchanged, so two callers with equal pids share a process-cap marker."
    fix: "In D11 state that `internal/gaterun` takes a final override set applied after the tier env and the test-cache-off rewrite, that the runner's redirects and `-mod=readonly` go there, and that the runner replaces the run marker with its own run id and `LYM_GATE_SLOT` with its own pool's slot. Extend the D11 criterion: a tier env setting `HOME` and `GOCACHE` still runs with the RAM paths, and the run marker differs from the caller's."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:174
    summary: "D12 says the caller renders commands and computes `{test_targets}` while the runner runs the same attempt code, but that code (`runInvocations`) narrows targets and renders itself and builds the counts, failures and slice-pressure inputs `retryTier` reads from its own counter; which side renders, narrows and counts is undecided, against the Goal's 'the caller keeps the counter'."
    fix: "In D12 state the split of `internal/gaterun`: the caller renders and narrows (and sends the rendered commands), the runner runs them under the guards and streams raw output, and the caller's counter builds the record, failures and the inputs of `runnerCrash` and `stoppedOnSlicePressure`; name the guard facts the result message carries for that (guard kills with their slice-pressure flag, process-cap line, memory-cap line)."
  - id: F9
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:111
    summary: "D7 compares the server's build id with 'the caller's' without saying what a build id is: `lym` and `lymfarm` never share Go's build id, `buildvcs` revision plus modified flag makes two dirty dev builds of different trees equal, and the deploy installs the two binaries by two renames, so a listener started between them sends a mismatched `lymfarm`."
    fix: "In D7 define the build id as the content hash of the `lymfarm` binary installed beside the caller's `lym`, read at connect, and compare it with the running server's own hash. Add to D1 that the install step writes `lymfarm` before `lym`. Extend the D7 criterion to a caller whose `lymfarm` differs only by a dirty-tree change."
  - id: F10
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:112
    summary: "D7's 'waits until it has no active run' does not say whether grants continue meanwhile: if they do, one caller's steady load starves another caller's update while runners of another build serve it, against D12; D9 marks the farm down only on a protocol mismatch, so a build-mismatched caller is up; the 10-minute limit paces two callers' swaps but does not stop them."
    fix: "In D7 state that a pending update holds new grants for that caller's requests only and marks the farm down for that caller until the swap, and that a server never grants a run to a caller whose build differs from its own. In D9 add the build mismatch to the down causes. Rewrite D7's rationale to say the 10-minute bound limits swaps between two callers of different builds to one per 10 minutes, and state that cost as a bound."
  - id: F11
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:113
    summary: "`--probe` is never defined, so a new binary can pass it, replace the old one, re-exec and then fail D9's start probes or crash; the working binary is gone and the farm stays down until the operator acts, against D7's purpose of keeping a working server."
    fix: "In D7 define `--probe`: it runs every D9 start probe and the handshake's local self-check, then exits 0. Keep the old binary beside the new one until the re-exec'd server has connected once, and have the snippet start the kept one when the installed one fails `--probe`. Add the case to the D7 criterion."
  - id: F12
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:216
    summary: "D15's local wait counts 'live Wait records of equal or higher priority', but `gateslot.Wait` holds only Site, PID and Started and `WaitDir` is per worktree, so the chooser has no priority to compare and does not see the hub's other worktrees' waiters."
    fix: "In D15 state that the local queue is read from the pool's priority tickets (the hub-wide queue directory `internal/gateslot/priority.go` keeps), each ticket gaining its tier and gate key, instead of Wait records; drop 'live Wait records' from D15 and D14's 'writes its Wait record with the farm's host' or say Wait gains a host for status only."
  - id: F13
    severity: MEDIUM
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:221
    summary: "D15 says the detached front's cap takes the longer of each host's figure, but `longWait` weighs whole calls by call id, and a call can run tiers on both hosts plus a no-verdict attempt, so no per-host figure exists and no-verdict records are not excluded from `ranEveryListedTier`."
    fix: "In D15 restate the cap rule over what `longWait` reads: a call counts toward a host's figure only when every tier it ran to a verdict ran on that host, no-verdict attempts are left out, and the cap takes the longer of the two hosts' medians. Extend the D15 tier0 row accordingly."
  - id: F14
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:150
    summary: "The 4096 MB free-space floor and the 8192 MB cache bound both live in `/dev/shm`, whose size on Septim is neither recorded nor set; on a tmpfs under about 12 GB the cache sits under its bound while free space sits under the floor, so the farm answers busy forever with no trim."
    fix: "In D10 have the server mount its own tmpfs for the RAM root with an explicit `size=` (a named constant, sized from Septim's recorded WSL2 memory), or record `/dev/shm`'s size on Septim with the command and output it rests on. In D13 make the trim also fire when a grant finds free space under the floor. Add `memory=` to D19's `.wslconfig` list if the size rests on it."
  - id: F15
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:178
    summary: "D12 puts the runner's one-slot pool 'in its run directory', the directory D10 `git init`s as the worktree root, so the pool's lock and holder files read as untracked files and the farm's stray check can fail a clean run."
    fix: "In D10 and D12 split the run's RAM directory into a `tree` subdirectory (the git-initialised worktree the tar unpacks into) and siblings for the pool, `HOME`, `TMPDIR`, caches and logs; the slot grant returns the tree's path."
  - id: F16
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:177
    summary: "The prebuilt `lym` built in the commitless farm tree is stamped `vcs.modified=true` with no `vcs.revision` (observed with go1.26.8: `go version -m` on a build in a fresh `git init` repository shows only `vcs=git` and `vcs.modified=true`), while a clean local worktree stamps its revision, so tests reading `buildvcs` can behave differently on the farm."
    fix: "In D12 state that the runner builds the prebuilt `lym` with the caller's revision and modified flag (sent with the tree and passed through `-ldflags` or a `GOFLAGS=-buildvcs=false` plus the identity lym reads), and record the observed stamping in D10's Evidence. Extend the D12 parity criterion with a test that reads the prebuilt binary's identity."
  - id: F17
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:181
    summary: "The server kills only the runner's process group, while the marker sweep that ends escaped processes locally runs inside the runner and dies with it; tmux servers and detached `lym` daemons a run started survive, keep using CPU and RAM after the slot is freed, and can recreate files in a run directory D10 deletes on connection loss in no stated order."
    fix: "In D12 run each runner in its own PID namespace (or cgroup) created by the server, end the run by killing that namespace's init (or the cgroup), free the slot once it is empty, and delete the run directory after that. Add the order to D10 and the case to the D14 tier1 criterion: a process that left the group is gone before the slot is granted again."
  - id: F18
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:191
    summary: "D13 assumes the caller's module cache holds every `cache/download` entry the farm lacks; after a module-cache clean the farm build fails under the file proxy and returns a result message, recorded as a failed tier, a false red against D17."
    fix: "In D13 have the caller run `go mod download` for the missing modules before sending, and turn a module it still cannot send into a pre-run failure that runs the tier locally (D17's first sentence). Add the case to the D13 tier1 criterion."
  - id: F19
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:125
    summary: "D8 installs with `apt-get` but never refreshes the package lists or runs non-interactively, so on a fresh base distro, the case D8 exists for, the install of `jq` can fail and mark the farm down."
    fix: "In D8 state the install sequence: `apt-get update`, then `apt-get install -y --no-install-recommends <packages>` with `DEBIAN_FRONTEND=noninteractive`, waiting on the dpkg lock up to a named bound; extend the D8 tier0 row with the rendered argv."
  - id: F20
    severity: MEDIUM
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:101
    summary: "D2 has pair start the listener and D6 has it write only `gate.farm.listen`, but D4 drains and exits the listener while `gate.farm.enabled` is false, so on a hub not yet opted in the snippet's bootstrap finds no listener."
    fix: "In D2 state that `lym gate farm pair` refuses on a hub whose `gate.farm.enabled` is false, naming `lym config gate --set farm.enabled=true` from the prime as the way forward; add the refusal to the D2 criterion."
  - id: F21
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:89
    summary: "D5's mutual HMAC challenge-response and per-frame MACs are not bound to a role or direction, so a host at a candidate address can reflect the farm's own challenge to pass the handshake and reflect frames back; the session key keeps it from forging new content, but the proof the record relies on does not hold as written."
    fix: "In D5 state that each proof is HMAC-SHA256 under the token over a role label ('farm' or 'caller') and both challenges, that the session keys are derived per direction, and that each frame's MAC covers its direction, sequence number, run id and type as well as its body; add a reflected-challenge case to the D5 criterion."
  - id: F22
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:156
    summary: "Several pairings share one run user, readable run directories and one GOCACHE, the install directory holds every pairing's token and the provisioned Go, and how a pairing reaches the server (argv or file) and the directory's modes are unstated, so a run of one hub can read another hub's tree, builds and token; no bound states this."
    fix: "In D11 state that the pairings file is root-only (mode 0600 under a root-only directory), that the Go distributions live in a separate world-readable directory, that a pairing reaches the server on stdin or that file and never in argv, and that run directories are mode 0700; add a Bound that runs of different pairings share the run user and the build cache, which holds while the farm serves loomyard alone, and name that the work hubs need a uid per pairing."
  - id: F23
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:284
    summary: "The D1, D7, D8, D10 and D11 tier1 criteria start a real farm server that runs as root, creates a run user, setuids and grants an ambient capability, which a non-root tier1 test on Neve cannot do, so the criteria cannot run at the tier they name and the Constraint 'no stand-in is needed' does not hold."
    fix: "Add to the Constraints a non-root mode of the server, selected by a test-only option, that skips the run-user creation and setuid and runs the runner as the current user in an unprivileged `unshare` user and network namespace (the mechanism D11's Evidence pins on Neve); name the steps left untested in that mode (user creation, setuid, apt) and the seam each takes; restate the D11 criterion's 'runs as the unprivileged run user' as a review check or move it to the untested list."
  - id: F24
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:157
    summary: "D11's namespace step is incoherent and its Septim premise unpinned: a runner that creates its own user namespace already holds CAP_NET_ADMIN inside it, while an ambient CAP_NET_ADMIN granted in the initial namespace gives the run user host-wide network control until it unshares; the Auto-mode assumption that Septim's WSL2 kernel allows unprivileged user namespaces is left to be found out, with evidence only from Neve."
    fix: "In D11 pick one mechanism: the root server creates the network namespace (`clone` with `CLONE_NEWNET`), brings loopback up and then drops to the run user before exec, so no user namespace and no ambient capability is needed; drop the ambient-capability sentence and the first Auto-mode assumption. If the user-namespace route stays, record Septim's `uname -r` and `unshare -Urn` result with its output instead of the assumption."
  - id: F25
    severity: LOW
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:193
    summary: "D13's Bound says callers then run locally under D14, which holds no such rule, and D4's Bound cites D15 for the one local rerun, which is D17's rule."
    fix: "In D13's Bound name what sends a held caller local (D15's move once the hold shows in the farm's queue report, or D17's busy fallback) and make the queue report carry the hold; in D4's Bound change '(D15)' to '(D17)'."
  - id: F26
    severity: LOW
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:201
    summary: "D14 asks the farm for the tier's slot count, but nothing decides what happens when a tier asks more slots than the farm's hello offers."
    fix: "In D14 state that a tier whose slot count exceeds the farm's is clamped to the farm's count, as `slots: all` is, or that the farm is then no candidate for it in D15; pick one and add it to the D14 tier0 row."
  - id: F27
    severity: LOW
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:147
    summary: "D10 sends only the worktree's `info/exclude` patterns, while the local stray check honours `core.excludesFile` too, so a file only the global excludes ignore is a stray on the farm alone."
    fix: "In D10 send the patterns of the caller's `core.excludesFile`, when set, with the `info/exclude` ones, and write both into the run's `info/exclude`."
  - id: F28
    severity: LOW
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:159
    summary: "The runner sets `GOPROXY` and `GOSUMDB` but not `GOTOOLCHAIN`, so a later `toolchain` line in `go.mod` would make `go` try to download a toolchain inside the loopback-only namespace."
    fix: "Add `GOTOOLCHAIN=local` to D11's list of variables the runner sets itself."
  - id: F29
    severity: LOW
    class: scope
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:230
    summary: "D16 does not say where a tier's shared build step runs when the tier goes to the farm; as the code stands `runBuild` runs locally inside the farm lease, using the caller's CPU with no local slot."
    fix: "In D16 state that a tier opting into the shared build step stays local, or that the build runs on the farm inside the farm lease; pick one."
  - id: F30
    severity: LOW
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/support-log.md:56
    summary: "The support log says the lens finding 'one token for several dial addresses' was fixed with a token per pairing, but D2 creates one token per hub."
    fix: "Change the support-log line to say D2 keeps one token per hub and the farm keeps one pairing per hub, or change D2 to the per-pairing token the log claims; make the two agree."
  - id: F31
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:161
    summary: "D11 says the server and runner never log paths of the tree, commands' output or test names, but the attempt code D1 moves into `internal/gaterun` logs each spawned tier command with its directory and rendered command, test targets included."
    fix: "In D11 state that `lymfarm` configures its logger to drop the attempt code's command spawn line, or that the shared spawn line logs only the tier name when run in the runner mode; keep the logs-in-RAM-root sentence."
  - id: F32
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:332
    summary: "The declared `PATTERN-gate-farm` text says only the tree, the tier's env, rendered commands and the caller's builds travel, while D8 sends a Go distribution, D13 module downloads and D10 exclude patterns."
    fix: "Rewrite the `PATTERN-gate-farm` adds text to name what travels by kind under the cap, such as 'only the tree, its exclude patterns, the tier's env, rendered commands, the caller's builds, toolchain and modules travel'."
  - id: F33
    severity: LOW
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:291
    summary: "The Auto-mode assumption that WSL2's resolver resolves the caller's host or `.local` name is unpinned, and the server's Go resolver does no mDNS without cgo and nss-mdns, which F2's static build removes."
    fix: "Drop the `.local` candidate from D2, or state that it is resolved only through WSL2's DNS forwarding to Windows; turn the assumption into an Open risks line naming the cost (a re-pair after an address change while down)."
  - id: F34
    severity: LOW
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:101
    summary: "D6 has pair write `gate.farm.listen` when empty but not which port it picks, so two hubs paired on one machine can pick the same port and the second listener fails to bind."
    fix: "In D6 state that pair picks a free port (bind to port 0, write the port it got) and writes host and port to the machine layer."
---

The round's eight focus entries were all reached; each is judged by the findings above.

### [BLOCKING] Bootstrap leaks the token and runs an unverified binary as root

**Location:** `_lym/discussion/decision-record.md:56` (D2)

**Issue:** The snippet's request names the token over plain `/dev/tcp`, D5 states the stream is unencrypted, and the snippet execs whatever the first answering candidate returns, as `wsl -u root`. D2's Bound covers only the listener side. Its claim that the binary "holds no hub code" is false for loomyard, whose `lymfarm` is built from the hub's tree.

### [BLOCKING] The first server binary has no probe, retry or link decision

**Location:** `_lym/discussion/decision-record.md:52` (D2, D7, D1)

**Issue:** D7's own rationale says a Neve glibc build may not start on Septim, which is the bootstrap case, and the bootstrap has no probe. A cut download stays installed because the snippet fetches only when none is installed. That also makes D7's "new pairing" remedy for a frozen-frame change a dead end. `tools/deploy` pins `CGO_ENABLED=1` for `lym`, and the record never says how `lymfarm` is linked.

### [BLOCKING] Second server instance sweeps live runs

**Location:** `_lym/discussion/decision-record.md:149` (D2, D10)

**Issue:** D10 sweeps run directories at server start, and nothing keeps a second server from starting. A double click or a second hub's shortcut starts one, so live runs lose their trees and return failing results, a false red. How a further pairing reaches a server that is already running is undecided.

### [BLOCKING] Local rerun holds no local slot

**Location:** `_lym/discussion/decision-record.md:238` (D17)

**Issue:** `runGreenAware` calls `retryTier` inside one `runWithSlots` body (`internal/gatecli/run.go:681-695`), so both attempts share the lease taken before them. For a farm attempt, the lease is the farm's. The untracked listing is taken before the first attempt (`run.go:687`), so the local rerun is judged against a listing from before the farm attempt.

### [BLOCKING] Runner TMPDIR breaks the lymtemp rule

**Location:** `_lym/discussion/decision-record.md:159` (D11, D10)

**Issue:** PATTERN-lym-files says "No code hands a child a `TMPDIR` that is not a run directory." D11 hands commands a plain RAM-root directory.

### [BLOCKING] WSL2 leak bounds rest on the doc alone

**Location:** `_lym/discussion/decision-record.md:138` (Goal, D9, D11, D19)

**Issue:** The entry requires the design to ensure no swap, mounted drive or Windows program can reach a run. Interop and drvfs are reachable without network access, and no probe checks any of the three settings.

### [MEDIUM] Runner env composition against the shared attempt code

**Location:** `_lym/discussion/decision-record.md:159` (D11, D13)

**Issue:** `runTierCommands` appends the tier env after the env it is handed (`internal/gatecli/tierrun.go:143`), then rewrites GOFLAGS (`:155`). The run marker comes from the caller's pid (`run.go:860`).

### [MEDIUM] Caller and runner split of rendering and counting is undecided

**Location:** `_lym/discussion/decision-record.md:174` (D12, Goal)

**Issue:** `runInvocations` narrows targets and renders commands itself (`tierrun.go:589-613`), and `runTierCommands` builds the record and the `retryTier` inputs from its own counter (`:135`, `:200-237`).

### [MEDIUM] Build id undefined

**Location:** `_lym/discussion/decision-record.md:111` (D7, D1)

**Issue:** No shared identity exists between `lym` and `lymfarm`. The `buildvcs` identity makes two dirty builds of different trees equal, and `tools/deploy` installs a binary by renaming it over the target, one rename per binary.

### [MEDIUM] Update waiting, the down rule and two callers

**Location:** `_lym/discussion/decision-record.md:112` (D7, D9, D12)

**Issue:** While an update waits, grants are neither held nor refused. D9 does not count a build mismatch as down. The 10-minute bound paces swaps between two callers but never stops them.

### [MEDIUM] `--probe` is undefined and a swap has no fallback

**Location:** `_lym/discussion/decision-record.md:113` (D7, D9)

**Issue:** D1 names the flag and D7 runs it, but neither says what it checks. Once the swap is done, nothing recovers a server that fails after its re-exec.

### [MEDIUM] Chooser's local inputs do not exist

**Location:** `_lym/discussion/decision-record.md:216` (D15, D14)

**Issue:** `gateslot.Wait` has only `Site`, `PID` and `Started`, and `WaitDir` is per worktree. Priority lives in the pool's tickets.

### [MEDIUM] Detached front's per-host figure

**Location:** `_lym/discussion/decision-record.md:221` (D15)

**Issue:** `longWait` measures whole calls by call id (`internal/gatecli/detachfront.go:506-539`). A call whose tiers ran on both hosts gives no figure for either host.

### [MEDIUM] tmpfs size unpinned; busy without trim

**Location:** `_lym/discussion/decision-record.md:150` (D10, D13, D19)

**Issue:** Both bounds sit in a tmpfs whose size the record neither states nor sets. The study warns that an oversized tmpfs can deadlock the machine (`docs/research/gate/septim-farm-study.md:230-231`).

### [MEDIUM] Runner state inside the git-initialised tree

**Location:** `_lym/discussion/decision-record.md:178` (D10, D12)

**Issue:** The pool writes lock and holder files under its directory. The stray check lists every untracked, non-ignored file under the root (`internal/gatecli/strayfiles.go:21`).

### [MEDIUM] Farm prebuilt lym carries another identity

**Location:** `_lym/discussion/decision-record.md:177` (D12, D10)

**Issue:** I pinned the stamping by building a two-file module in a fresh `git init` repository with go1.26.8. `go version -m` listed `vcs=git` and `vcs.modified=true` and no revision. The build itself succeeds, so a commitless tree does not block the prebuild.

### [MEDIUM] Escaped processes outlive the runner

**Location:** `_lym/discussion/decision-record.md:181` (D12, D10, D14)

**Issue:** `runTiedChild`'s marker sweep runs in the runner process (`internal/gatecli/child.go`). Killing the runner's group leaves session leaders that a test started.

### [MEDIUM] Missing module zip gives a false red

**Location:** `_lym/discussion/decision-record.md:191` (D13, D17)

**Issue:** A build that fails under the file proxy still returns a result message, and D17 treats a run that returns one as a verdict.

### [MEDIUM] apt install without a list refresh

**Location:** `_lym/discussion/decision-record.md:125` (D8)

**Issue:** A fresh distro's package lists may be empty or stale, and the record names no refresh step and no non-interactive mode.

### [MEDIUM] Pairing before opt-in

**Location:** `_lym/discussion/decision-record.md:101` (D2, D4, D6)

**Issue:** The listener that pair starts drains at once on a hub whose `gate.farm.enabled` is false.

### [MEDIUM] Proofs and MACs not bound to role or direction

**Location:** `_lym/discussion/decision-record.md:89` (D5)

**Issue:** A symmetric challenge-response that is not bound to roles can be reflected. The session key keeps a reflector from injecting content of its own choosing.

### [MEDIUM] Isolation across pairings is unbounded

**Location:** `_lym/discussion/decision-record.md:156` (D3, D11, D13)

**Issue:** D3 and D7 allow several pairings, and D11 and D13 give them one run user and one cache. D2's token file and the install directory's modes are unstated.

### [MEDIUM] Root-only steps against tier1 criteria

**Location:** `_lym/discussion/decision-record.md:284` (Constraints, Acceptance criteria)

**Issue:** The gate runs as a non-root user, and the record names no seam or mode that lets a test drive the server's root steps.

### [MEDIUM] Namespace mechanism and the Septim premise

**Location:** `_lym/discussion/decision-record.md:157` (D11, Auto-mode assumptions)

**Issue:** The ambient capability and the user namespace are redundant or wrong together. The evidence cited is from Neve alone, while the server runs as root and needs no unprivileged user namespace at all.

### [LOW] Bound cross-references

**Location:** `_lym/discussion/decision-record.md:193` (D13, D4)

**Issue:** D13's Bound cites D14 for a rule D14 lacks, and D4's Bound cites D15 for D17's rerun.

### [LOW] Tier slot count above the farm's

**Location:** `_lym/discussion/decision-record.md:201` (D14)

**Issue:** The hub's tiers may ask more slots than the farm's two.

### [LOW] Global excludes not sent

**Location:** `_lym/discussion/decision-record.md:147` (D10)

**Issue:** `--exclude-standard` reads `core.excludesFile`, and D10 does not send it.

### [LOW] GOTOOLCHAIN left to its default

**Location:** `_lym/discussion/decision-record.md:159` (D11)

**Issue:** `go.mod` carries no `toolchain` line today, so this costs nothing until one is added.

### [LOW] Shared build step under a farm lease

**Location:** `_lym/discussion/decision-record.md:230` (D16)

**Issue:** `runGreenAware` runs `runBuild` inside the lease body (`internal/gatecli/run.go:682-686`).

### [LOW] Support log's token claim

**Location:** `_lym/discussion/support-log.md:56`

**Issue:** The log says the lens finding was fixed with a token per pairing, while D2 creates one token per hub.

### [LOW] Logging rule against the shared code

**Location:** `_lym/discussion/decision-record.md:161` (D11, D1)

**Issue:** `runInvocations` logs `"gate test: spawning tier command"` with `dir` and `command` (`internal/gatecli/tierrun.go:626`).

### [LOW] PATTERN-gate-farm text

**Location:** `_lym/discussion/decision-record.md:332` (PATTERN changes)

**Issue:** The declared rule lists fewer kinds of data than the decisions send.

### [LOW] `.local` resolution unpinned

**Location:** `_lym/discussion/decision-record.md:291` (Auto-mode assumptions)

**Issue:** The assumption carries no pin, and the fallback it relies on is already an Open risk.

### [LOW] Listen port choice

**Location:** `_lym/discussion/decision-record.md:101` (D6)

**Issue:** D4 shows a bind failure but does not prevent the collision.

## Rejected

- Bound-breaker's claim that a reflected handshake lets a fake caller send a binary the root server runs: every later frame needs the session key derived from the token, so a reflector cannot forge an update frame. The binding gap is kept at MEDIUM as F21.
- Bound-breaker's claim that leaving out inherited entries "by value" drops a hub `env` entry equal to the session's: D11 lists the hub `env` module's entries as sent whatever their value, so the rule goes by source, not by value.
- Interactions' BLOCKING severity for cross-pairing reads: the run's network namespace keeps a token read inside a run from being used from it, and work hubs are out of scope, so it is kept at MEDIUM as F22, with a bound to state.
- The handler's own suspicion that `go build` fails in a commitless repository: a build in a fresh `git init` repository with go1.26.8 exits 0, so the prebuild is not blocked; only the stamping differs (F16).
- Interactions' D10 and D12 deletion-order item: folded into F17.
