```yaml
lens: bound-breaker
outcome: reported
```

The bound-breaker review found 1 BLOCKING, 4 MEDIUM and 4 LOW findings. One BLOCKING finding concerns the window verb's placement child, which contradicts D7 and D3.

## Findings

1. **BLOCKING — D13 against D7 and D3: the window verb's `place-window` child is a host lym verb over the area hub and writes under the hub.**
   - `kwinplace.Spawn` starts `lym reed place-window --hub <hubPath>` with its working directory set to the hub (`internal/kwinplace/child.go`).
   - It then runs `runproc.Register(fabriclayout.RunProcDir(hubPath), ...)`. The window watch registers under `HubOwner` the same way.
   - With D7 in force, the child's root pre-run cwd check refuses it, so a window opened inside an area is never placed. D13's claim that it is "placed as one opened on the host" breaks.
   - If the child is exempted instead, it becomes a host process that writes run records under the hub root. Its paths come from `fabriclayout`, not from D3's `openat2` beneath-the-root rule. An agent turns the run-process directory into a link and steers a host write outside the area.
   - D7's exempt list does not name `place-window`, and D13 leaves the registration's place open.

2. **MEDIUM — D9 against D6: `cap-memory` accepts attach clients opened through the `window` verb, and their commands.**
   - D9 accepts a pid that carries a seccomp filter and descends from the supervisor. The record says this refuses "the operator's attach clients".
   - Under D13 the supervisor runs Konsole, which runs the host `lym reed attach`, which runs the client. That client and every `detach-client -E` command under it descend from the supervisor and carry D4's filter.
   - Counterexample: an `-E` command asks `cap-memory` (kind `pane`) for its own pid and moves into a pane scope. The supervisor then ends the attach scope when the client exits, but this process survives with the terminal open. That breaks D6's "no process of the scope holds the terminal when a host process gets it back".
   - The check needs to refuse pids in an attach scope, or the attach clients the record lists.

3. **MEDIUM — D3: `lym area start` after a supervisor crash does not refuse while the old area still runs.**
   - D3 says a dead supervisor means `lym area stop` then `lym area start`. Yet `start` with "no live supervisor" spawns a new one, and `boot` does nothing because the old server answers.
   - The new supervisor's socket is a new inode, so the old tree's file grant (D5) cannot reach it.
   - Its descent check refuses every old process, so every pane cap falls back silently, and `slack-relay` and the host exits fail for the old tree.
   - Counterexample: the supervisor is killed, the operator runs only `lym area start`, and it reports success.
   - `start` needs to refuse, naming `lym area stop`, when the area's scopes still hold processes and no live supervisor exists.

4. **MEDIUM — D2 and D5: the new shared creel root is not on D2's list of host-side inputs.**
   - D2 refuses write grants on, under or above listed host inputs. The lym temp root, the creel root, `/tmp/tmux-<uid>` and other hubs' area roots are not listed.
   - Counterexample: an area file `write` entry naming `/tmp` or `/tmp/lym-<uid>` passes the start check.
   - Area agents can then unlink any hub's `creel.sock` and bind their own. They answer `confirm` and receive mail as any hub, including trusted ones, and can replace other hubs' tmux sockets.
   - Every area is now granted connect on the creel root, so a planted listener there is reached by all of them.

5. **MEDIUM — D5 and D8: "covers hubs added later with no restart" fails under Neve's `/tmp` aging.**
   - Neve's `/usr/lib/tmpfiles.d/tmp.conf` has `q /tmp 1777 root root 10d`, and `/tmp` is tmpfs.
   - systemd-tmpfiles skips live sockets but removes empty, aged directories. Two counterexamples follow:
     - Every daemon is down for more than 10 days, so the creel root is removed. The next daemon recreates it, the area's grant still follows the deleted inode, and no hub is reachable until the area restarts.
     - An area hub's own creel directory sits empty for more than 10 days, so its `MAKE_SOCK` grant is lost and its own daemon can no longer bind.
   - The record does not mention aging.

6. **LOW — D8 and D5: the creel root granted at start is not tied to the socket paths readers use.**
   - The grant uses `lym area start`'s host temp root, which follows that shell's `TMPDIR`. Each daemon records its own path.
   - Nothing checks that a recorded path lies below the granted root, so a hub whose daemon ran with another `TMPDIR` fails with `EACCES` without a word.
   - An entry written by an older binary has no socket path, and the record does not say how a reader outside an area then finds it.

7. **LOW — D6: the old-`hubs.json` fallback cannot work inside an area.**
   - D6 grants read on `<per-user lym state dir>/hubs/` only, so the old `<per-user lym state dir>/hubs.json` is unreadable inside.
   - The harm is nil, because older daemons sit at the old path, which no area is granted. The record should still say that the fallback is skipped inside an area.

8. **LOW — Acceptance criteria tiers: two criteria say `tier1` but need a running tmux server, which is `tier2` by `PATTERN-test-speed`.**
   - "D3, D4: a pane process that calls `clone3` …" is marked `tier1`.
   - "D3, D4: the inside test holds for a pane process and an attach client's command" is marked `tier1`.

9. **LOW — D6: `attach-scope` refuses any caller that carries a seccomp filter.**
   - Counterexample: the operator runs `lym reed attach` from a host terminal that is itself filtered, such as one inside Claude Code's Linux sandbox or a Flatpak terminal. It is refused, and no way forward is named.

## Claims attacked

| Claim | Result |
|---|---|
| D1: no process outside the area needs to decide connects | held; inherited descriptors are close-on-exec and no verb returns one |
| D3: kernel check (Landlock disabled, or ABI below 9) | held |
| D3: the socket exists before the ruleset is built | held |
| D3: the subreaper is needed for D9 | held |
| D3: connects keep working after the supervisor dies | held |
| D3: `start` after a supervisor crash | broken (finding 3) |
| D3: inside test, no exit from a scope through `cgroup.procs`, `clone3` or the bus | held |
| D3: a supervisor's host-side children test as outside | held; they carry no filter |
| D3: the symlink rule | held for the creel directory, which has no `MAKE_SYM` or `REFER` grant |
| D4: the foreign-ABI rule covers `clone3` | held, provided the x32 syscall bit is checked as well as the arch |
| D4: a filter is never lost | held |
| D5: read grants reach no socket | held |
| D5: abstract sockets and the journal | held, per the study |
| D5: hubs added later need no restart | broken (finding 5) |
| D5: the operator's `connect` bound | held |
| D6: hard-linking another hub's socket into the area | held; source and destination both lack `REFER` |
| D6: a symlinked `tmux-<uid>` steering the attach client's extra grant | held, if D3's `openat2` rule applies to building the ruleset |
| D6: the old-`hubs.json` fallback | broken (finding 7) |
| D6: `attach-scope` caller rule | broken for filtered host terminals (finding 9) |
| D8: older daemons never reachable | held for older binaries; finding 6 covers the root mismatch |
| D8: `SO_PEERPIDFD` catches a reused pid | held, since fdinfo `Pid: -1` survives reaping |
| D8: a socket fd passed between processes | held |
| D9: the relay is refused | held |
| D9: attach clients are refused | broken (finding 2) |
| D12: the relay's connect into the area hub's creel directory | held under D3 |
| D13: what reaches Konsole's and `place-window`'s arguments | held for the arguments; placement broken (finding 1) |
| D2: refusal of write grants over host inputs | broken for the creel root (finding 4) |
| Constraints on `x/sys` and the machine-record fields | held |

## Tool calls

- Grepped `internal/kwinplace/*.go` for hub and config reads: the context did not show what `place-window` resolves or writes.
- Read `/usr/lib/tmpfiles.d/tmp.conf` and `/tmp`'s mount type: the context did not have Neve's `/tmp` aging policy.
- Read `internal/kwinplace/child.go` for `Spawn`'s arguments, working directory and `runproc.Register` call: the context had only its signature.
