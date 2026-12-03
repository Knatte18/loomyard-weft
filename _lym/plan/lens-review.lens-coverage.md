```yaml
lens: coverage
outcome: reported
```

Coverage lens: every decision and acceptance criterion of the decision record checked against the cards that carry it and the planned tests that reach it.

**Findings**

1. **BLOCKING — D12 (card 22): a false claim leaves the relay taking its creel shortname from a hub file.**
   - Card 22's Intent says: "The relay's creel mailbox already takes the hub's socket path and shortname from the registry through `creelcli`'s client (the creel part)."
   - Outside an area, `internal/creelcli#hubGeometry` (`internal/creelcli/hubdirectory.go:180-190`) calls `hubgeom.CreelGeometry(hubPath, root.Path())`. That function reads the hub's Bolt shortname record (`internal/hubgeom/creelgeom.go:20-24`) and the host temp root.
   - The relay runs outside the area. Its mailbox comes from `slackcli#newProgramMailbox`, then `creelcli#NewProgramClient`, then `hubGeometry`. So it reads an agent-writable hub file.
   - D12 says it takes these "from the hub's area-registry entry, never from the host temp root or hub files". No card changes that path, and no test would catch it.

2. **MEDIUM — D3, symlink rule (fidelity): the host creel daemons and the relay's other reads under the hub are carried by no card.**
   - D3 says every host-side process touching an area hub opens nothing under the hub root, the area root or an area hub's creel socket directory through a link. That list names "the host creel daemons" and "the socket holder", besides the relay.
   - Card 5 lists the helpers' users: the supervisor, `stop`, attach and the relay's forwarding read.
   - Two cases have no card:
     - Another hub's host creel daemon connecting into an area hub's creel socket directory still dials a plain path.
     - The relay reads the hub's slack module (D12's Bound) and its creel mailbox, with no `OpenBeneath` or `DialBeneath`.

3. **MEDIUM — D3 criterion "a link planted under the hub root at a path `lym area stop` and the supervisor open, neither follows it" (tier1): only the helper is tested.**
   - `TestOpenBeneath` (card 5) tests the helpers in isolation.
   - No test plants a link and runs `stop` or the supervisor. If card 13's runproc read or card 11's socket cleanup used `os.Open`, nothing would fail.

4. **MEDIUM — D3 criterion "an area process cannot unlink the supervisor's socket or bind one at its path" (tier1): no planned test.**
   - Card 7's `TestClient` covers only the peer-pid half.
   - None of card 13's `TestArea` subtests tries an unlink or a bind at the socket path from a pane.

5. **MEDIUM — D3/D7/D13 criterion "`boot` refuses `<hub>/x/wt`" (tier1): untested.**
   - Card 17 assigns that half to card 11. Card 11 plans only `TestRefreshTimes`, and its Intent says "The supervisor's start, its boot … are covered by the tier2 flow test (card 13)".
   - Card 13's subtest list has no `boot` refusal of a worktree below the hub root.

6. **MEDIUM — D6 criterion "an attach while `legacy_tiocsti` reads `1` refuses" is effectively deferred.**
   - Card 16 says the subtest "skips unless it reads `1` on the host".
   - Neve reads `0` (Constraints), so the refusal is never reached.
   - It guards input injection into the host shell. A seam on the sysctl path, or a tier0 check of the pure judge, would reach it.

7. **MEDIUM — D7 guard paths outside the cwd walk: no test reaches `lymcwd`'s installed guard or the `--hub-path` checks.**
   - In `TestAreaHubRefusal`, `lym reed up` in `<hub>/x/wt` is refused by `RootCheck`'s cwd walk, before `lymcwd.resolveCore`. `lym reed window` calls `GuardPath` directly, per card 17.
   - No test reaches these:
     - the guard `lymcwd#resolveCore` calls, for a path argument through `cliwire`'s told directory;
     - `GuardPath` on `lym reed watchdog --hub-path`;
     - `GuardPath` on `lym creel daemon --hub-path`;
     - `GuardPath` on `lym slack relay --hub-path` without `--area-supervised`.
   - D7 is the host boundary.

8. **LOW — D3 criterion "reed boots an area hub's server through `lym area start` from outside": the reed-side outside branch is reached by no test.**
   - Card 14 tests `lym area start --hub` directly. It says D7 refuses every other host reed verb, and attach goes through `areacli.Attach`.
   - So the outside half of `hubgeom.ReedGeometry`'s `BootArea` (spawning `lym area start --hub`) is never run by a test. It may be unreachable in production too.

9. **LOW — D11 criterion names "a `git push` over HTTPS".**
   - Card 21's `TestArea` subtest runs `git credential fill` in its place, so the push path that git actually takes is not reached.

10. **LOW — D3 host-server operand: start and stop hard-code `/tmp/tmux-<uid>/<hub key>`.**
    - Cards 12 and 13 hard-code that path, as D3 names it.
    - `tmuxkit.Main` points `TMUX_TMPDIR` at a private run directory, so the "hub running outside an area" `TestArea` subtest's host server is not at `/tmp/...`. Its start-refusal and stop-kill rows cannot reach the server through that path.

11. **LOW — D2 operand: "every … install location the operator's engine configs name" is not carried.**
    - Card 3 and card 12 read only `known_marketplaces.json` directory sources.

12. **LOW — D7 refusal step (card 17): the hub-tree assertion may fail on the exit hook.**
    - `notifyExitAndSweep` skips only the sweep and its config load.
    - `logger.NotifyExit(code)` still arms the durable sink on exit 1 (`internal/logger/sink.go:333`), which may write a log under the anchor.
    - The card does not say the refused path skips `NotifyExit`'s arm.

13. **LOW — D9 bound and D12's supervised-relay check: tested only in tier2, which skips on ABI 8.**
    - Card 15's `cap-memory` pid admission (seccomp filter, ancestry, scope kind) is security-critical, as is card 23's `SupervisedRelay` parent-pid check ("Any other `--area-supervised` start is refused").
    - Both are reached only by tier2 `TestArea`, which skips on every machine until the ABI 9 boot.
    - No lower-tier test pins the admission judge over recorded `/proc` trees.

**Criteria and decisions with no finding**

Every other criterion and decision is carried, with a planned test where it needs one:
- D1, D3 boot, environment, inside test and clone3 → card 13 `TestArea`, card 6 `TestEnv`
- D3/D15 kernel → card 4 `TestCheckKernel`, card 12 `TestAreaCLI`
- D5 connects, refresh and grants → cards 13, 11 and 3
- D2 write and marketplace checks → `TestCheckWrites`, `TestAreaCLI`
- D6 area root → card 1 `TestOpenRoot`
- D6 writes, attach and environment → cards 13 and 16
- D6/D8 cross-hub post and machine record → card 13
- D7 → card 17 (bar finding 7)
- D9 → cards 9 and 15
- D10 → card 20 tier3
- D11 → card 21
- D12 relay and forwarding link → cards 23 and 22
- D14 → card 24
- D16 → card 25
- D17 → cards 26, 10 and 1

**Further tool calls**
- grep of `internal/lock` and `internal/state` for read-only opens: to check whether D6's read-only shared lock inside an area needs a card. My context lacked the lock open flags.
- Read of `internal/lock/lock.go` `AcquireReadLock`: same reason. It goes through `flock.New` and `RLock`, so no finding.
