---
verdict: BLOCKING
findings:
  - id: F25
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:127
    summary: "D3 builds an allow-listed environment for the tmux server only, so the launcher `lym area exec`, and the sessions and watchdogs `boot` has it start, keep the supervisor's host-shell environment inside the area's one Landlock domain, where any pane can read an exported GH_TOKEN or ANTHROPIC_API_KEY from `/proc/<pid>/environ`."
    fix: "In D3 (the launcher bullet at line 115 and the environment sentences at lines 127-136), state that the supervisor starts `lym area exec` with the allow-listed environment, built before the exec, never with its own, so the launcher and every process it starts, the server, each session boot and each watchdog included, hold nothing outside the list. Reword the Bound at line 135 to: a variable the operator exports reaches no process of the area unless the list names it. Extend the D3 tier2 criterion at line 663: from a pane, no readable `/proc/<pid>/environ` of a process of the area, the launcher's, the server's and a watchdog's included, holds any of the listed variables. Unverified: the same-domain read itself was not run, since Neve has no ABI 9 kernel; it rests on Landlock's documented ptrace rule and proc_pid_environ(5)."
  - id: F26
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:604
    summary: "The added Constraint treats an exited, unreaped sender as harmless, and D8's fdinfo check lets it pass, but a scope holding only zombies counts as empty and can be removed, after which the zombie's cgroup path reads `...scope (deleted)`, fails D3's whole-name scope match, and the daemon takes the sender for a host process and accepts its post to another hub."
    fix: "In D8 (lines 337-338), replace the fdinfo check: after its `/proc` reads, the daemon refuses a peer whose pidfd polls readable. pidfd_open(2) on Neve documents a pidfd as readable once its task terminates and becomes a zombie, so this refuses zombie and reaped senders alike, and polling sends no signal, so Landlock's signal scope does not apply. In D3's inside test (lines 147-150), match the scope name after removing a trailing ` (deleted)`. Replace the Constraint at lines 601-604 with the pidfd poll fact and its pin. Extend the D8 tier2 criterion at line 701: a connecting process that has exited unreaped, whose area scope has been removed, with the request written by another process holding the inherited socket, is refused. The route to such a state is D9's `cap-memory`: it moves a forked child into its own run scope, the child connects and exits, its parent does not wait, and the parent writes the request. Unverified: the ` (deleted)` suffix is from the kernel's cgroup-v2 documentation as recalled, not read or run here, and systemd's removal of the emptied transient scope was not run."
  - id: F27
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md:164
    summary: "The reordered `lym area stop` says it 'first' stops every area scope, ending every process in them, which contradicts its opening sentence about ending runs through `runproc` and, followed as written, ends every in-area run process by a scope stop, against PATTERN-child-processes' declared text that a run's processes end only via `internal/runproc`."
    fix: "In D3's stop bullet (lines 160-169), state one order: first end the hub's in-area runs and hub processes through `runproc`'s end verbs, signalling only a pid whose cgroup is a scope of the area; then list and stop the area's scopes, which ends only what those verbs left and the supervisor with its host-side children; then the host lym processes and the creel daemon; last `kill-server`. This keeps the waiting `lym reed attach` ending after its attach scope. Drop 'It first' from line 164 and the dangling ': D7 exempts `lym area`' at line 163, or make the latter its own sentence. In D17's PATTERN-child-processes bullet (lines 559-564), add that a stop of an area scope, like `kill-scope`, ends only leftovers no `runproc` end verb reached."
prior:
  - id: F20
    status: resolved
  - id: F21
    status: resolved
  - id: F22
    status: resolved
  - id: F23
    status: resolved
  - id: F24
    status: resolved
---

# Discussion review, round 3

The five prior findings are resolved. Three new defects sit on lines the last fixes changed.

On the focus questions:

- **Host-side process definition:** it reaches a replaced-binary dobby, a worktree-build lym and the reed watchdog.
  The cwd set at the dobby, relay and watchdog spawn sites matches what D3 says.
  The stop order is F27.
- **Server environment:** F25.
- **`write` rows:** another hub's recorded root is refused, and the bound and the D16 non-claim are stated.
- **TIOCSTI and pidfd:** both source reads name file, function and tag.
  Reading fdinfo sends no signal, so the signal scope does not affect it; the liveness check fails for another reason (F26).
- **Open risks:** the bullet carries the text the added entry gives.

### [BLOCKING] The launcher keeps the host shell's environment inside the area

**Location:** `_lym/discussion/decision-record.md:127`, with the launcher bullet at line 115.

**Issue:** D3 filters "the server's environment" and says nothing about the environment `lym area exec` is started with.
The supervisor inherits the shell that ran `lym area start`, and the launcher is its child.
The launcher restricts itself and then starts every in-area process, so it is in the same Landlock domain as the panes.
`/proc` is granted read, `/proc/<pid>/environ` takes a `PTRACE_MODE_READ_FSCREDS` check (proc_pid_environ(5)),
Landlock allows that within one domain, and Yama's `ptrace_scope` 1 on Neve restricts attach-mode access only.
The Goal says no agent reads a secret outside the area.
The acceptance criterion measures a pane's own environment, so it passes with the secrets readable.

### [BLOCKING] An exited sender in a removed scope tests as a host process

**Location:** `_lym/discussion/decision-record.md:604`, with D8 at lines 337-338.

**Issue:** D8 promises that an agent cannot post as `EXTERNAL` to another hub by exiting before the daemon reads it.
Its liveness check passes an unreaped sender, so the promise rests on what `/proc` shows for a zombie.
I ran a zombie under an allow-all filter on Neve's 7.0.0-31 (`setpriv --seccomp-filter`):
it showed `State: Z`, `Seccomp_filters: 1` and its original cgroup path.
That holds only while the cgroup exists.
cgroups(7) counts a cgroup with no non-zombie member as empty, so an area scope can be removed under the zombie.
The path then gains ` (deleted)`, and D3's "whole name" rule no longer matches it.
`SO_PEERCRED` keeps naming the connecting process, so another holder of the socket can send the request after the removal.

### [BLOCKING] `lym area stop` has two orders, and one bypasses `runproc`

**Location:** `_lym/discussion/decision-record.md:164`.

**Issue:** line 160 opens with ending the runs through `runproc`'s end verbs, signalling only pids in area scopes.
Line 164, changed this round from "It then" to "It first", stops every scope before anything else.
After that, no pid is left in an area scope, and the later `runproc` pass covers host processes only.
The declared PATTERN-child-processes text, which binds this record, says a run's processes end only via `internal/runproc`.

## Rejected

These were seen and not raised, since an incremental round takes new findings at BLOCKING only and none of them reaches it.

- D6 sets `GOCACHE` and `GOMODCACHE` but not `GOPATH`.
  Go 1.26 keeps checksum-database state under `$GOPATH/pkg/sumdb` (`cmd/go/internal/modfetch/sumdb.go`),
  which the area can neither read nor write, so adding a new dependency inside an area would likely fail. Not run.
- D2 does not say that a `write` row and the host-side inputs are compared after resolving symlinks,
  so a linked row, or a shell-startup file linked into a granted directory, could pass the start check.
- The host-side process definition covers the tmux server, the creel daemon and lym binaries.
  A non-lym process an agent detached before the area was on survives the stop, and D16 lists no non-claim for it.
