---
verdict: BLOCKING
prior:
  - id: F35
    status: open
  - id: F36
    status: open
  - id: F37
    status: resolved
  - id: F38
    status: resolved
  - id: F39
    status: resolved
  - id: F40
    status: resolved
  - id: F41
    status: resolved
  - id: F42
    status: open
findings:
  - id: F43
    carries: F36
    severity: BLOCKING
    class: design
    location: "_lym/discussion/decision-record.md:219"
    summary: "D11 isolates by a list of masked paths plus a network namespace, so its Bound is still false. Host daemon sockets elsewhere under /run (journald, systemd-resolved, the system D-Bus) stay reachable, giving name lookups from the host's network and journal writes to WSL2's disk. AF_VSOCK, the transport to the Windows host, is not isolated by a network namespace. The read-only remount of / leaves every submount writable. This breaks the declared PATTERN-gate-farm text 'a run stays in RAM, loopback-only'."
    fix: "Change D11 from listing known-bad paths to closing each class. (1) Mount the empty tmpfs over /run whole, in place of /run/WSL, and over /mnt/wsl besides /mnt/wslg, /tmp, /var/tmp and /dev/shm; the probes' injected set still replaces the list. (2) State that the bind remount covers one mount only, and that the runner also remounts read-only, or masks, every other disk-backed mount it finds in /proc/mounts. (3) Before the first command, the runner installs a seccomp filter, inherited by the whole tree, that refuses socket() with AF_VSOCK, refuses io_uring_setup (which can create sockets past such a filter) and refuses a non-native syscall ABI. That seccomp is available on Septim's kernel is unverified here. Pin the AF_VSOCK fact in Evidence: Linux added vsock network namespaces in 7.0, for vhost-vsock and loopback only (https://stefano-garzarella.github.io/posts/2026-02-11-vsock-netns/), not for the Hyper-V guest transport WSL2 uses. Rewrite the Bound and the PATTERN-gate-farm text to match, keeping the text under the rule-text cap. Extend the D11 tier1 criterion: a command in a farm run cannot create an AF_VSOCK socket, and cannot write to a second disk-backed or injected writable mount."
  - id: F44
    severity: BLOCKING
    class: design
    location: "_lym/discussion/decision-record.md:185"
    summary: "D9 refuses every start while /proc/sys/fs/binfmt_misc/WSLInterop exists, with no pin that D19's [interop] enabled=false removes that entry. WSL's source and docs indicate it is registered once for the whole VM whatever the distro sets, so a Septim set up as D19 says may never start the farm."
    fix: "Settle the fact in D9 from WSL's source at a named version and record it. Read so far: src/linux/init/main.cpp Initialize writes the registration with no InteropEnabled check (its call site was not read); src/linux/init/config.cpp uses InteropEnabled only to gate the non-VM registration and the VM mode's vsock listener; https://wsl.dev/technical-documentation/interop/ says that for WSL2 mini_init registers the interpreter at the virtual machine level. If the entry survives the setting, drop the WSLInterop refusal from D9, its rationale, D19's refusal sentence and the D9 tier1 criterion. Then either refuse a start when /etc/wsl.conf, read through the injected probe paths, lacks [interop] enabled=false, or rest the run's protection on D11's masks, the unset WSL_INTEROP and an AF_VSOCK refusal, and state that as the bound."
  - id: F45
    severity: BLOCKING
    class: design
    location: "_lym/discussion/decision-record.md:55"
    summary: "D2's candidates are the caller's host name and LAN addresses, but D6 has pair write gate.farm.listen as 'the machine's host' and the listener binds that address. On Neve the host name resolves to 127.0.1.1, so the listener is on loopback only and Septim can reach no candidate. The fix site is D6 (line 131)."
    fix: "In D6, have pair write the wildcard address 0.0.0.0 with the picked port, never the host name or one LAN address (an address that changes would then fail the bind, against D3's changed-address case). In D2, state that the candidates hold no loopback address. State the bound of the wildcard bind: the listener answers on every interface, protected by D5's proof and by the bootstrap serving only binaries a pairing named. Record as Evidence that `getent hosts Neve` prints `127.0.1.1 Neve`, and that Go's net.Listen documentation says a host name gets a listener on at most one of its addresses (src/net/dial.go, go1.26.8). Add a D6 tier0 criterion: pair writes a wildcard listen address, and the rendered candidates hold no loopback address. Every planned test runs over loopback, so none would catch this."
  - id: F46
    severity: BLOCKING
    class: design
    location: "_lym/discussion/decision-record.md:388"
    summary: "PATTERN-test-stand-ins requires a stand-in for something outside to answer only recordings and to be held to them by a contract test. The record plans an apt-get stand-in with the real apt-get left untested, and probe and RAM-root tests over injected /proc and mount-table contents with no recording or contract test named."
    fix: "In Constraints and Acceptance criteria, name for each stand-in its recording and contract test. apt-get: record its answers from the real tool with source, date and version, and add a tier1 contract test that runs the real `apt-get -s install` unprivileged and compares what lym reads with the recording (I did not run this; a held-lock answer likely needs one recording made as root). The swap, mount-table and binfmt contents behind D9's injected paths and D10's RAM root seam: use recorded lines only, never hand-written ones, run the production reader over every recording in a tier0 test, and add a contract test that reads this host's real /proc/swaps and /proc/mounts. A Windows-drive drvfs line and a WSL binfmt entry can only be recorded on a WSL machine; ask the parent for the operator to record them on Septim before the run, and record the answer."
  - id: F47
    carries: F35
    severity: LOW
    class: design
    location: "_lym/discussion/decision-record.md:411"
    summary: "The shortcut target now fits, but the criterion the fix added cannot pass as written: it demands a target holding no field of the pairing, while D2's fixed target holds the install directory, which D2 lists as a pairing field. D2's Evidence also still carries the unverified 260-character figure and the rejected loader's measurements, on which the design no longer rests."
    fix: "Reword the D2 tier0 criterion: for a pairing with the longest candidate list, the shortcut target is exactly `wsl -d Ubuntu -u root -- bash <install directory>/start-<hub>` and holds no token, digest or candidate. Move the Evidence lines about the 260-character Target field and the 376 and 280 character measurements to the support log's Rejected alternatives."
  - id: F48
    carries: F42
    severity: LOW
    class: consistency
    location: "_lym/discussion/decision-record.md:232"
    summary: "D11 says the server and runner never log paths of the tree or test names, but changes only internal/gaterun's spawn lines. The runner's git calls log their directory (internal/gitexec/gitexec.go:292), and guard lines that move into gaterun log the test binary, directory and test filter (internal/gatecli/memoryguard.go:286, internal/gatecli/watchdog.go:145)."
    fix: "In D11, replace the never-logged claim with what the design delivers: the runner's spawn lines in gaterun name the tier alone; other lines of shared code may name tree paths and test names; every log stays in the RAM root and none reaches WSL2's disk."
---

### [BLOCKING] Isolation by listed paths leaves host sockets, vsock and submounts open

**Location:** `_lym/discussion/decision-record.md:219` (Bound at lines 240-243)

**Issue:** The masks added for F36 close the Windows sockets the finding named, but the method is a deny-list, and the Bound claims more than it delivers.

- On Neve, `/run/dbus/system_bus_socket`, `/run/systemd/resolve/io.systemd.Resolve` and the sockets under `/run/systemd/journal` are all `srw-rw-rw-`.
  None is on D11's mask list.
  A network namespace does not cut a filesystem socket, so a run can ask the host's daemons to resolve names,
  and can hand journald lines that it keeps on disk where its storage is persistent.
  Neither call was driven.
  D19 does not turn systemd off; whether Septim runs these daemons was not checked.
- `unshare -Urm sh -c 'mount -o remount,bind,ro / && findmnt -rno TARGET,FSTYPE,OPTIONS'` on Neve shows `/` as `ro`,
  while `/dev`, `/dev/shm`, `/run`, `/tmp` and `/boot/efi` (vfat, on disk) stay `rw`.
- AF_VSOCK network namespaces do not cover the guest transport WSL2 uses (source in the fix), and WSL's own interop listens on vsock.
  Not driven on a WSL machine.

### [BLOCKING] The interop probe may refuse every correctly set up Septim

**Location:** `_lym/discussion/decision-record.md:185`

**Issue:** The probe rests on an unpinned fact, that the binfmt entry is absent once the distro turns interop off.
What I could read points the other way: the WSL2 registration is VM-wide and is not gated by the distro's setting.
If so, the start script stops at the machine exit code on every start, and no planned test sees it, since each injects the probe paths.
Nothing was checked on a WSL machine.

### [BLOCKING] The listener binds loopback on Neve

**Location:** `_lym/discussion/decision-record.md:55`, fix site at line 131

**Issue:** `getent hosts Neve` prints `127.0.1.1 Neve`, from line 7 of `/etc/hosts`.
A listener bound to the host name is unreachable from the LAN, so the farm never connects.
The D6 sentence may predate this round's edits; the finding is raised on D2's rewritten candidate list, which it defeats.

### [BLOCKING] Planned stand-ins have no recording or contract test

**Location:** `_lym/discussion/decision-record.md:388`

**Issue:** `PATTERN-test-stand-ins` says of an outside thing's stand-in that "What it answers is recorded from the real thing, never written by hand" and that "A contract test drives the real thing".
The record says apt-get is left untested behind a recorded stand-in, and names no source for the contents behind the injected probe paths or the RAM root seam.
Much of this text is older than this round.
The incremental rule limits new findings to changed hunks, but a violation of a listed constraint is to be recorded, and the constraint wins.

### [LOW] The shortcut-target criterion contradicts D2

**Location:** `_lym/discussion/decision-record.md:411`

**Issue:** The target `bash <install directory>/start-<hub>` holds a pairing field, so a test of the criterion as written fails.
The fixed target itself is about 54 characters plus the hub's short name, so its length is not in doubt.

### [LOW] The no-paths logging claim is still wider than the change

**Location:** `_lym/discussion/decision-record.md:232`

**Issue:** The spawn-line rule added for F42 covers the prebuild line it named, but not the shared code's other lines.
The logs stay in RAM, so this is a false statement and not a leak.

## Rejected

Focus verdicts that are not defects:

- D2 bootstrap: the shortcut target is short enough for any plausible limit, and a fetched binary is checked against the pairing's SHA-256 before it runs.
  The token's passage through PowerShell history is stated and bounded.
- D11 namespaces: the mount namespace is private before `/proc` is mounted, by `Unshareflags`; go1.26.8's `syscall/exec_linux.go` lines 473-478 show the remount.
- D8 toolchain: `/usr/lib/go-1.26` links `api`, `lib`, `misc`, `src`, `test` and `pkg/include` into `/usr/share/go-1.26`, and the search found no links there.
  Resolving every link as D8 says covers them.
  Judged from the layout; no resolved copy was built, since this round writes only the review file.
- D10 reuse: one mount is kept, run directories are swept after the lock, and the criterion covers it.
- D12 attempt split: `emptyTierFailure`, `RunDir` and the listed guard settings are covered; `noTestNotice` reads only `vstest` runs, which stay local.
- D11 prebuild spawn line: covered by the new sentence.

Observed but not raised, being below BLOCKING in an incremental round:

- D12's list of what the runner receives omits the tier's `memory_mb` and `parallel` (`internal/gatecli/tierrun.go:566` and `:629`).
  A `memory_mb` cap also needs a systemd user manager, which the run user lacks.
  The result message has no field for a prebuild failure or a refusal.
- D15 estimates holders and waiters by tier and gate key, and names no run time for those that run no tier.
- D11 sets `GOTELEMETRY`, which the environment cannot set: `GOTELEMETRY=off go env GOTELEMETRY` printed `local`.
- D13's bound leaves the module cache out, so no trim ever shrinks it.
- D2's PowerShell pipe into `wsl` and its shortcut creation rest on tool behaviour with no pin and no test.
- D8 names the OS packages for loomyard, and no decision or config key says where a hub's list comes from.
- No `Review:` criterion covers the run-user creation or the RAM root's mount and resize, which the non-root mode skips.
- The non-root mode's read-only `/` would also freeze a test RAM root that sits on `/`; on Neve `/tmp` is a separate tmpfs, which hides it.
- D2 names a start script by the hub's short name alone, so hubs of one name on two machines overwrite each other's.
