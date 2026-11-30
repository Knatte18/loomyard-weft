# Support log — closed-area-on-landlock-abi9

## Interview

This session ran autonomously with no advisors; every question below was settled by the writer and is an auto-pick in the ledger.

### Turn 1 — inputs read

- The entry (T2), with its operator decision of 2026-11-30: ABI 9 only, no fallback for ABI 8, cross-hub creel and the Slack relay stay.
- The stored records of P7 `closed-area` and its four parts, and the study `docs/research/platform/landlock-abi9-kernel-2026-11-30.md`.
- No `Decision for closed-area-on-landlock-abi9:` note is on the board. `lym loom peers` lists no peer touching the area's packages; `fabric-core-pull-replay` changes the probe file's path set only through a shared stencil seed line.
- Three lookups: creel socket derivation and peer credentials; the machine record's fields and the PATTERN cap; the probe's ruleset and the studies' scope and `clone3` findings.

### Turn 2 — questions and picks

1. Inside test without the seccomp listener (the study's open question).
   Recommended and picked: keep a static filter refusing `clone3` and foreign ABIs, no listener (D4).
   Alternatives: a cgroup-only test (broken by `clone3` with `CLONE_INTO_CGROUP`); a marker of Landlock in `/proc` (none exists, by the area study).
2. Other hubs' creel sockets under grants fixed at start.
   Recommended and picked: one creel root holding a directory per hub, the root granted as one directory (D5, D8).
   It keeps the study's rule of a directory holding only that socket, and reaches hubs added later with no restart.
   Alternatives: a grant per hub directory, read from the records at start (the study's reading; needs a restart per new hub);
   one shared directory holding every socket (an area hub's daemon would need write on every hub's socket).
3. The area-aware creel level.
   Picked: dropped. The socket move and the inside-test refusal land in one change, so placement under the creel root is the gate an older daemon fails.
4. The reused-pid guard once `SCM_PIDFD` goes.
   Picked: keep it through `SO_PEERPIDFD`, which `golang.org/x/sys` v0.45.0 defines (D8).
5. Which Landlock rights the ruleset handles on a 7.3 kernel with ABI 11.
   Picked: ABI 9's filesystem rights and the two scopes, no network right (D6), so behaviour does not change with the kernel and TCP and UDP stay open.
6. The supervisor's socket grant.
   Picked: a file grant; a supervisor restart already means an area restart, since D9 needs the old tree to descend from it (D3, D5).
7. The attach client's sibling domain.
   Picked: one extra grant on the directory holding the hub's tmux socket (D6).
8. A missing `connect` entry at start.
   Picked: the start refuses, naming it (D5); a grant needs an existing file.
9. The entry's "Cross-hub creel to trusted hubs only, as today".
   Picked: today's rule, where every hub is reachable and trust governs authority (D8, Auto-mode assumptions).
10. Decision ids.
    Picked: keep the old Sketch's D1 to D16 so the study's verdicts map onto them; D4 becomes the static filter and D15 the kernel floor.
11. The old record's added entries.
    Folded: the shellguard rows into Scope; `TSYNC_ESRCH` dropped with the listener; the deploy origin and branch into D2 and D13; the pseudo-terminal bound into D6, D16 and Open risks; the removed area file into D8; the window placement into D13.

### Turn 3 — lens review

Six forks ran; all six returned a report, saved beside this log as `support-log.lens-<lens>.md`.

- existing-paths, interactions, walkthrough, bound-breaker (BLOCKING, merged): the `window` verb's `place-window` child is a host lym verb D7 refuses and reads hub config and writes run records under the hub. Fixed: D13 starts it as `lym area place-window` from the area state directory, reading nothing under the hub, with built-in desktop defaults and its records in the area state directory; new D13 criterion.
- interactions (BLOCKING), walkthrough and bound-breaker (MEDIUM), merged: `lym area start` with a dead supervisor and a live tree starts a second domain. Fixed: D3 refuses with `lym area stop` as the way forward; new D3 criterion.
- interactions (MEDIUM): nothing creates the creel root before the ruleset. Fixed: D3 creates the creel root and the hub's own directory; new D3, D5 criterion.
- bound-breaker (MEDIUM): `/tmp` aging can remove the creel root or the hub's creel directory. Fixed: D5 has the supervisor refresh their times daily, citing Neve's `tmp.conf` and tmpfiles.d(5).
- walkthrough (LOW): a hand-recreated creel root breaks the grant. Fixed: stated as a D5 bound.
- bound-breaker (MEDIUM): D2's host inputs omit the lym temp root and creel root. Fixed: D2 lists the host lym temp root with its creel root, `/tmp/tmux-<uid>` and other hubs' area roots; D2 criterion extended.
- bound-breaker (MEDIUM): D9 admits attach clients and their commands opened through the `window` verb. Fixed: D9 accepts only the supervisor's, pane and run scopes; D9 criterion extended.
- walkthrough (MEDIUM): no signal tells lym it is inside an area. Fixed: D3 has lym apply the inside test to itself and parse its scope for the hub key; new D3 criterion.
- walkthrough (MEDIUM): the attach client's restriction lacks `no_new_privs` and `TSYNC`. Fixed: D6 states the launcher's order for it; new D6 criterion.
- walkthrough and bound-breaker (LOW): a filtered host shell cannot attach and gets no way forward. Fixed: D6 names attaching from an unfiltered terminal; covered by the new D6 criterion.
- leanness (MEDIUM), interactions and existing-paths (LOW), merged: one daemon per hub across the socket move sat in a plan note. Fixed: moved into D8, naming the binary-replaced poll; new D8 criterion; note removed.
- existing-paths (LOW): `slackgeom.go` and `hubsverb.go` derive the socket from the caller's temp root. Rejected: D8's rule that inside an area every socket path comes from host-written records already covers them.
- bound-breaker (LOW): an entry without a socket path is unexplained, and `TMPDIR` can put a daemon's socket outside the granted root. Fixed: D8 says how such an entry reads, and D5 has `lym area show` name sockets outside the granted root.
- bound-breaker (LOW): the old `hubs.json` fallback cannot work inside. Fixed: D6 limits it to readers outside an area.
- bound-breaker (LOW): two criteria marked `tier1` need a tmux server. Fixed: both are `tier2`.
- leanness (LOW): kernel-route and GRUB detail. Fixed: the route is cut from Constraints and the GRUB risk dropped; the study and D14 step 1 carry them.
- leanness (LOW): Constraints bullet describing today's code. Fixed: cut; `relevant.md` holds it.
- leanness (LOW): Scope Out repeats the Open risks line. Fixed: the Scope bullet points at Open risks.
- leanness (LOW): unbulleted tier and skip paragraph in Acceptance criteria. Fixed: the skip rule moved to Constraints; each bullet names its tier.
- leanness (LOW): D3 and D5 both say the supervisor's socket exists before the ruleset. Fixed: kept in D5 only.
- leanness (LOW): history in the Goal. Fixed: shortened to the replaced Sketch's name.
- board-scope (MEDIUM, class decision): does the Sketch on T2 meet "rewrite the P7 records"? Kept for the parent: the Open risks line is now phrased as that question.
- board-scope (LOW): one creel root grant departs from the entry body's restart sentence. Rejected: it meets the entry's need with no restart and is recorded as an auto-pick.

## Rejected alternatives

- A seccomp connect supervisor or AppArmor profile for kernels below ABI 9: ruled out by the operator's decision of 2026-11-30 (D15).
- Dropping the seccomp filter and the inside test's filter half: an area process could leave its scope through `clone3` with `CLONE_INTO_CGROUP` and test as a host process at another hub's daemon.
- Refusing `io_uring_setup` in the filter: Landlock checks the socket's path at lookup, so io_uring's connect meets the same grants.
- A grant per other hub's creel directory, fixed at start: a hub added or newly trusted later is unreachable until the area restarts.
- Keeping each creel socket directly in the lym temp root with file grants: a daemon restart makes a new socket file that the grant no longer covers.
- Keeping the area hub's creel socket in its area root: granting that directory to other areas would grant the hub's tmux socket too.
- Keeping the area-aware creel level: the socket move already keeps older daemons out of every area's grants.
- Handling every right the running kernel offers: rights of ABI 10 and later would refuse what the area does not grant, varying by kernel.
- A directory grant for the supervisor's socket: it buys a supervisor restart without an area restart, which D9's ancestry check forbids anyway.

## Review rounds

_No rounds yet._

## Question ledger

- Inside test: static `clone3` and foreign-ABI filter kept (D4). Auto-pick: it is the only test that holds without a `/proc` marker of Landlock.
- Creel socket placement: one granted creel root with a directory per hub (D5, D8). Auto-pick: covers restarts and hubs added later.
- Area-aware creel level dropped (D8). Auto-pick: the socket move gates older daemons.
- Reused-pid guard through `SO_PEERPIDFD` (D8). Auto-pick: keeps the old acceptance criterion for a sender that exits early.
- Ruleset handles ABI 9 rights only (D6). Auto-pick: the same behaviour on 7.1 and 7.3.
- Supervisor socket as a file grant (D5). Auto-pick: restarts are area restarts.
- Attach client's extra grant on the tmux socket directory (D6). Auto-pick: the sibling domain needs it.
- Missing `connect` entry refuses the start (D5). Auto-pick: fail closed.
- "Trusted hubs only, as today" read as today's reachability and trust rule (D8). Auto-pick: the entry says "as today".
- Decision ids kept from the old Sketch (D4 and D15 repurposed). Auto-pick: maps the study's verdicts.
- Replacing P7's records and removing `area-apparmor-barrier`: settled by the arbiter's added entry; the parent folds this record into P7 after approval, and P7 stays parked.
- Placement of an area hub's windows with built-in desktop defaults (D13). Auto-pick after the lens review: the hub's desktop config is agent-written.
- Supervisor refreshes the creel directories' times daily (D5). Auto-pick after the lens review: keeps `/tmp` aging from cutting the grant.
- lym finds itself inside an area through the inside test on its own pid (D3). Auto-pick after the lens review: needs no environment marker an agent could change.
