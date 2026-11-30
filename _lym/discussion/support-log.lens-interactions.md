```yaml
lens: interactions
outcome: reported
```

Lens: interactions — every pair of the record's decisions that touches the same state, run through its failure and restart paths, then each criterion checked against the decisions it names.

**Findings**

1. **BLOCKING — D13 × D7 (place-window).** D13 starts the host-side placement child, but D7 refuses it, and exempting it would let agent-written hub config run on the host.
   - Evidence: `kwinplace.Spawn` starts `lym reed place-window --hub <hubPath> …` with `cmd.Dir = hubPath` (`internal/kwinplace/child.go`).
   - The child "reads the desktop config there" (child.go line 36) and registers under `fabriclayout.RunProcDir(hubPath)`.
   - D7 refuses every host lym verb whose cwd or `--hub-path` lies under an area hub. Its exempt list (`lym area`, `lym reed attach`, the relay, creel `deliver`/`confirm`, `version`, help) leaves out `place-window`, so the child refuses before it places anything.
   - Exempting it as it stands would have it read agent-written desktop config under the hub (the D7 criterion with `desktop.machine.yaml` naming a script) and write a run record under the hub, both from the host.
   - The record has to say what `place-window` takes when the window verb starts it: no hub cwd, no hub config read, no hub-side registration. It should also add it to D7's exemptions with that bound.

2. **BLOCKING — D3 (start with no live supervisor) × D3 (supervisor death leaves the area alive).** A dead supervisor no longer ends the area, yet `lym area start` still spawns a fresh supervisor over the surviving tree.
   - On ABI 8 a dead supervisor left every connect failing with `ENOSYS`. Now connects keep working, so tmux, dobby and creel live on.
   - D3 says `lym area start` "with no live supervisor, spawns a detached `lym area supervise`" and boots. That creates a second launcher and a second Landlock domain beside the surviving tree.
   - `boot` sees a live server and starts none, so the new supervisor is no ancestor of the old tree. D9 then refuses that tree's caps, and the new record omits the old scopes, which `kill-scope` needs.
   - New children land in a sibling domain: the signal and abstract scopes split, and the old server's tmux socket is ungranted there.
   - This breaks D3's invariant that "every process of the area descends from its one restriction". D3's own line, "the hub restarts with `lym area stop` and `lym area start`", is advice that nothing enforces.
   - Needed: `lym area start` refuses while a scope of the area holds a process and no supervisor lives, naming `lym area stop` as the way forward, plus a criterion for it.

3. **MEDIUM — D5 × D8 × D3 (creel root existence at start).** No decision has `lym area start` create the creel root before the launcher builds the ruleset.
   - D5 grants `<host lym temp root>/creel/` as a directory, and a Landlock rule binds an existing file.
   - D8 has `lym area start` create only the area hub's own directory under the root; the root's own creation is unstated.
   - After a reboot clears `/tmp`, an area started before any host daemon has its ruleset build fail, or grant nothing.
   - The D5/D8 criterion "a creel daemon of a hub started after the area connects … with no area restart" depends on this.
   - Needed: `lym area start` creates the creel root (0700, owner-checked) before boot, which also makes the hub's own directory creatable.

4. **LOW — D8 × the Notes (socket move across a deploy).** D8 says "a daemon of an older binary binds at the old path", but a new-binary client finds no socket under the creel root and, per creel's start-on-missing, starts a second daemon for the same hub.
   - The only guard is a plan-writer note. That rule lives on the hosts of hubs without an area too, which D8 changes for every hub.
   - The one-daemon-per-hub requirement could be a D8 bullet with a criterion.

**Pairs checked**
- D3 boot order × D5 supervisor-socket file grant (socket exists before the ruleset): held.
- D3 supervisor death × D5 file grant (restart means an area restart): held as a rule, broken in enforcement (finding 2).
- D3 start with no supervisor × D3 "connects keep working" × D9 ancestry: broken (finding 2).
- D3 inside test × D4 filter (the filter half, the `clone3` refusal): held.
- D3 inside test × D6 attach client (scope first, then ruleset and filter): held.
- D6 `attach-scope` refusing a filtered caller × D4 filter installed after the verb: held.
- D9 "carries a filter and descends from the supervisor" × D6 attach clients × D12 relay: held (both refused, as the D9 criterion states).
- D3 `lym area stop`, scopes by name × D12 relay in the supervisor's scope: held.
- D5 creel root grant × D8 per-hub directories × D6 make/remove socket on the own directory: held.
- D5 × D8 × D3 creel root existence at start: broken (finding 3).
- D8 own creel directory writable inside × D3 host-side `RESOLVE_NO_SYMLINKS` (no make-symlink right granted): held.
- D8 placement gate × D14 order (socket move and inside test land before the boot): held.
- D8 old-binary daemon × creel start-on-missing: weak (finding 4).
- D8 registry entry × D12 relay socket path × D7 cross-hub reads: held.
- D8 removed area file × D7 area-file check: held.
- D2 write-grant refusal × D6/D8 derived write grants (hub creel directory): held.
- D6 TMPDIR at the area root × D8 in-area paths from records: held.
- D6 no network right × D16 TCP/UDP non-claim × the Auto-mode line: held.
- D5 "no read grant carries the right" × D6 "every right but `LANDLOCK_ACCESS_FS_RESOLVE_UNIX`" on the hub and area roots: held.
- D5 journal datagram refusal × D16's dropped datagram non-claim: held.
- D13 window × D7 exemption of `lym reed attach`: held.
- D13 `place-window` × D7: broken (finding 1).
- D13 deploy × D2 `deploy`/`deploy_branch` × D8 `repository`: held.
- D15 × D3 kernel check × its criterion: held.

**Criteria and constraints:** each D-id criterion was checked against its decisions. The D13 window criterion (`place-window` arguments) assumes the child runs, which finding 1 contradicts. The D5/D8 "daemon started after the area" criterion depends on finding 3. Every other criterion is consistent.

Tool call: read `internal/kwinplace/child.go` around `Spawn` and grepped its hub and config inputs. My context had only the subagent's one-line note on `Spawn`, not the child's cwd, config read or registration.
