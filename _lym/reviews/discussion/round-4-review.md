---
verdict: BLOCKING
prior:
  - id: F43
    status: resolved
  - id: F44
    status: resolved
  - id: F45
    status: resolved
  - id: F46
    status: open
    answer: "The apt-get -s narrowing is sound for that one answer. The record still has a mount contract test that cannot pass, root apt-get answers that nobody records before the run, a RAM-root recording that cannot name the test's directory, and WSL recordings with no command or place."
  - id: F47
    status: resolved
  - id: F48
    status: resolved
findings:
  - id: F49
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:236
    summary: "D11's read-only remount pass takes its mounts from /proc/mounts, which still lists the mounts the fresh /proc hides. Remounting such an entry fails, a failed mount step ends the runner, and D9's probe runs that step, so the server never starts on such a host. Reproduced on Neve at /proc/sys/fs/binfmt_misc."
    fix: "In D11, say the remount pass skips a mount at or below /proc, as well as one at or below a masked path, because the fresh /proc already hides the old subtree. Say it also skips any other entry hidden by a later mount over a parent directory. Write the exempt type list whole in place of 'and the like'. Record the Evidence: on Neve, inside `unshare -Urnpm --fork --mount-proc`, /proc/mounts still lists an autofs and a binfmt_misc entry at /proc/sys/fs/binfmt_misc, and `mount -o remount,bind,ro` on that path exits 32. Add to the D11 tier1 criterion that the runner starts on a host whose old /proc holds a submount."
  - id: F50
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:266
    summary: "The Bound says the code closes core dumps, but its only mechanism is RLIMIT_CORE 1, which any process of a run may lower to 0. By D11's own Evidence and core(5), a limit of 0 is ignored for a piped dump, so that process's crash is piped out in full."
    fix: "In D11, make the seccomp filter keep the limit at 1: setrlimit, and prlimit64 with a non-null new limit, whose resource argument is RLIMIT_CORE are skipped. Return either an error or errno 0; errno 0 (SECCOMP_RET_ERRNO with data 0, which seccomp(2) says does not execute the call) keeps a test that runs `ulimit -c 0` from failing. The resource and pointer arguments are plain integers the filter can compare. State this in the Bound, and add to the D11 tier1 criterion that a command which sets RLIMIT_CORE to 0 still reads 1 afterwards. The kernel's special case for exactly 1 rests on the record's own Evidence; I could not fetch fs/coredump.c to check it."
  - id: F51
    severity: BLOCKING
    class: consistency
    location: _lym/discussion/decision-record.md:483
    summary: "The declared PATTERN-gate-farm text says only the tree, excludes, tier env, commands, guard settings and caller builds, toolchain and modules travel, but the record also sends package names (D8), the caller's revision, modified flag and timeout (D12), and the slot priority and expected run time (D14)."
    fix: "Replace the PATTERN-gate-farm bullet's text with: Sending a gate tier run to a farm: only via `farmlisten` and `farmserve` over `farmwire`, dialling out; of the caller's files only the tree, excludes, builds, toolchain and modules travel, beside run settings; a run stays in RAM and loopback-only, `/run` masked, vsock refused. (test) The rule text before (test) is 277 characters by `wc -m`; the current text is 280, which the round-3 fixer-report calls the cap."
  - id: F52
    carries: F46
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:418
    summary: "The stand-in plan still cannot be carried out: the mount contract test requires this host's entries to match recordings from other machines, no one records the root apt-get answers the stand-in needs, a recorded mount table cannot name a test-chosen RAM root, and the WSL recordings are left to the implementation run."
    fix: "Four changes, in Constraints, Auto-mode assumptions and the Stand-ins and D10 criteria. (1) The contract test compares what lym reads, never the entries themselves: the production reader parses this host's real /proc/swaps and /proc/mounts, and the test checks that the fields it reads (swap file name; mount source, target, type) are found where the recordings have them. It requires no equal swap presence, type or source. (2) Drop the RAM-root mount-table recording and its seam: run the D10 tests' server inside an unprivileged user and mount namespace, where the tmpfs mount at a test directory is real (on Neve, `unshare -Urm` mounted a tmpfs with size=10m and refused a shrink below its use). That the runner's own nested user namespace still starts there is unverified. (3) apt-get: `apt-get update` runs unprivileged with Dir::State, Dir::State::status, Dir::Cache and a file: source list redirected (on Neve it exited 0 inside `unshare -Urm` with APT::Sandbox::User=root), so contract-test the update answer that way. For the install and held-lock answers, which I did not try without root, name who records them, with which commands, into which path, before the implementation run. (4) For the Septim recordings, name the commands and the path they are saved to, and say the drvfs line is recorded while automount is still on, since D19 turns it off. List them and the root apt-get recordings under Open risks as something the parent must ask the operator for before the implementation run, since the fixer cannot send that request."
---

# Discussion-Review, round 4

### [BLOCKING] The remount pass fails on mounts hidden under the fresh /proc

**Location:** `_lym/discussion/decision-record.md:236` (D11), through D9's start probe.

**Issue:** D11 remounts read-only every `/proc/mounts` entry of a type outside the list, and skips only entries under a mask.
The fresh `/proc` hides the old `/proc` subtree but leaves its entries listed.
Reproduced on Neve inside `unshare -Urnpm --fork --mount-proc`:
the autofs and `binfmt_misc` entries at `/proc/sys/fs/binfmt_misc` were still listed, and the remount of that path exited 32.
Every other entry I tried remounted (I left out the masked paths and `/snap`).
Septim registers `WSLInterop` under that same path, which `internal/termwindow/termwindow.go` reads, so I infer the mount is there too.
Whether the open list "and the like" exempts `binfmt_misc` or `autofs` is left to the plan writer.
As written, the farm never starts, and the non-root tier1 tests fail on Neve.

### [BLOCKING] A run can switch core dumps back on

**Location:** `_lym/discussion/decision-record.md:266` (D11 Bound), mechanism at line 250.

**Issue:** An unprivileged process may always lower its own limit, soft and hard.
The kernel aborts a piped dump only at the value 1, per the record's Evidence, and core(5) on Neve says `RLIMIT_CORE` is otherwise ignored for a piped dump.
A shell script or daemon that disables core dumps the usual way, by setting 0, therefore gets its crash piped to the VM's collector.
The Bound's claim and the entry's no-crash-dump requirement then do not hold.

### [BLOCKING] The record sends more than its PATTERN entry lets travel

**Location:** `_lym/discussion/decision-record.md:483`.

**Issue:** The declared text, "only the tree, excludes, tier env, commands, guard settings and caller builds, toolchain and modules travel", is a closed list.
D8 sends package names, D12 the revision, modified flag and timeout, and D14 the priority and expected run time.
The diff that adds the entry would break it.

### [BLOCKING] The stand-ins still have no workable recordings or contract test (carries F46)

**Location:** `_lym/discussion/decision-record.md:418`, the Stand-ins criterion at lines 461–463, the assumption at line 432.

**Issue:**

- The contract test "compares a swap entry's presence and each mount's type and source" of this host with the recordings.
  Neve lists `/swapfile` and numbered snap loop mounts, Septim set up as D19 says has no swap, and a farm run has its own masks.
  One set of recordings cannot match them all, and tier1 itself goes to the farm.
  PATTERN-test-stand-ins asks for a comparison of the fields and classification lym reads.
- The tier1 criterion installs "through the installer seam's recorded stand-in", which needs real update and install answers recorded as root.
  The record names nobody who records them before the run, and their only comparison with the real tool is the D21 trial, after landing.
- The RAM-root seam answers recorded mount-table lines, whose mount point is wherever they were recorded.
  A test may cut a recording but not rewrite it, while the non-root mode keeps its RAM root in a directory the test names.
  The mount it stands in for needs no root inside a user namespace.
- The `drvfs`, `9p` and `wsl.conf` recordings can be taken by hand, but the record names no command or place,
  and hands the implementation run a halt to ask for them.
  The fixer-report says the request to the parent was never sent.

## Focus questions

- **D11 isolation.**
  Host sockets are closed for `/run` and the other masked paths, and the Bound states the rest honestly.
  vsock is covered by the seccomp refusal whatever the namespace does.
  Disk writes are closed by type, but the pass fails as above, and the core-dump claim is false.
- **Start probes on a D19 Septim.**
  The swap, `wsl.conf`, drive-mount and closed-port probes can pass; the mount step cannot as written.
  The `WSLInterop` fact is recorded with its sources as unsettled, and the design rests on neither answer.
- **Listener bind.**
  D6 now writes a wildcard address and D2 holds no loopback candidate.
  No test would catch a listener that binds loopback despite that value.
- **Stand-ins.**
  See the carried finding.

## Rejected

These are below BLOCKING, so this incremental round does not raise them.

- D11 calls seccomp on Septim's kernel unverified, though it can be pinned:
  `arch/x86/configs/config-wsl` on `linux-msft-wsl-6.6.y` of `microsoft/WSL2-Linux-Kernel` has `CONFIG_SECCOMP=y` and `CONFIG_SECCOMP_FILTER=y`.
- The D11 tier1 criterion omits the `io_uring_setup` and non-native ABI refusals.
  Its injected set replaces the mask list, so nothing checks that the production list holds `/run`.
- The D11 criterion's "non-loopback address of the host" does not exist inside a farm run, where this tier1 test will itself run.
- The D6 tier0 criterion pins the written address, not the address the listener binds.
- Pairing again while the listener runs finds the port held by that listener, and D4 drains only when a key turns it off, not when the address changes.
- A port taken by binding port 0 comes from the outbound range (32768–60999 on Neve), so an outgoing connection can hold it at a listener restart.
- D10's refused shrinking remount has no pin (it reproduced on Neve), and D8's `apt-get` lock behavior has none.
- D9's Evidence about what "the reviewer read" is deliberation that belongs in `support-log.md`.
- The non-root mode and the injected probe set skip the uid drop, the RAM root and the default masks, and no bound says how a production start cannot select them.
- `PATTERN-gate-farm` is marked `(test)`, and no criterion names the test that enforces it.
